# GnuPG on macOS

Instructions for installing GnuPG, creating a signing key, configuring Git and GitHub, and backing the key up.

These steps assume a current macOS release, the default zsh shell, and Homebrew. They cover commit and tag signing. They do not cover smart-card tokens or the commercial GPG Suite.

---

You may use the installation and configuration script, which manages the steps outlined below.
```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/vellamo-dev/kb/main/shell-utils/darwin/install-gpg.sh)"
```

---

## Install GnuPG

Install Homebrew if it is not already present:

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the installer notice and add Homebrew to the shell profile. On Apple silicon the prefix is `/opt/homebrew`; on Intel Macs it is `/usr/local`. Open a new terminal after installation so `brew` is on `PATH`.

Install GnuPG, the native passphrase dialog, and the paper backup tool:

```shell
brew update
brew install gnupg pinentry-mac paperkey
```

Confirm that the Homebrew binary is the one that will be used:

```shell
gpg --version
which gpg
```

`which gpg` must point inside the Homebrew prefix, typically `/opt/homebrew/bin/gpg`. If it does not, the shell has not picked up the Homebrew path.

## Configure the agent and pinentry

GnuPG stores keys under `~/.gnupg`. The directory must be private, and the agent must use `pinentry-mac` so Terminal, Git, and GUI applications can request the passphrase through a native dialog.

Create the configuration. This replaces `gpg-agent.conf`. If that file already contains other settings, edit it instead of overwriting it.

```shell
mkdir -p ~/.gnupg
chmod 700 ~/.gnupg
printf 'pinentry-program %s\n' "$(brew --prefix)/bin/pinentry-mac" > ~/.gnupg/gpg-agent.conf
chmod 600 ~/.gnupg/gpg-agent.conf
gpgconf --kill gpg-agent
```

Add the following to `~/.zshrc` so the agent can prompt from the current terminal:

```shell
export GPG_TTY="$(tty)"
```

Reload the profile:

```shell
source ~/.zshrc
```

Check the dialog with a throwaway signature. Cancel or complete the prompt; either result confirms that pinentry is wired up.

```shell
echo "pinentry test" | gpg --clearsign
```

When the dialog appears, enable the option to store the passphrase in the macOS Keychain if that is acceptable on this machine. The Keychain then unlocks the key for later Git operations.

## Inspect keys and copy the fingerprint

List secret keys:

```shell
gpg --list-secret-keys --keyid-format LONG
```

The output looks like this. The values are examples; copy them from your own listing.

```text
sec   ed25519/A1B2C3D4E5F60718 2026-10-02 [SC] [expires: 2028-10-02]
      7C4E1A9B2D8F6053E1C4A7B09D2F6E8A1B3C5D70
uid           [ultimate] Your Name <12345678+USERNAME@users.noreply.github.com>
ssb   cv25519/1122334455667788 2026-10-02 [E] [expires: 2028-10-02]
```

Three different identifiers appear. Only one of them is used in the commands below.

| What you see | Where it is | Use it? |
| --- | --- | --- |
| Fingerprint | The 40 hexadecimal characters on the line directly under `sec` | Yes. This is the value to paste. In this example it is `7C4E1A9B2D8F6053E1C4A7B09D2F6E8A1B3C5D70`. |
| Long key ID | The 16 hexadecimal characters after the slash on the `sec` line, here `A1B2C3D4E5F60718` | No. It is only a shorter display form of the same key. |
| Short key ID | The last 8 characters of the long key ID, here `E5F60718` | No. Short IDs are easy to collide with another key. |

The fingerprint is a checksum of the whole public key. The long key ID is the last 16 characters of that fingerprint, and the short key ID is the last 8. Every command in this document that selects a key uses the fingerprint, written as `FINGERPRINT`. Do not type that word. Replace it with the 40 characters from the line under `sec`, with no spaces.

A signing-only key has no `ssb` line. Ignore any fingerprint under `ssb`: that belongs to a subkey, not to the key Git and GitHub should receive.

Public keys are listed with the same layout:

```shell
gpg --list-keys --keyid-format LONG
```

## Choose the GitHub identity

GitHub commit verification uses the address embedded in the key. It does not need to be a mailbox that receives mail.

1. Open [GitHub email settings](https://github.com/settings/emails).
2. Enable **Keep my email addresses private**.
3. Copy the `noreply` address shown there.

Accounts created after 18 July 2017, and accounts that re-enable the privacy setting, receive an identifier-based address:

```text
ID+USERNAME@users.noreply.github.com
```

Older accounts may still show `USERNAME@users.noreply.github.com`. Prefer the identifier-based form. It remains valid if the username later changes. Clearing and re-enabling the privacy setting issues that form.

Use the same address for the key user ID and for `git config user.email`. A mismatch is the usual reason a signed commit still appears as unverified.

## Generate a signing key

Prefer an interactive generation. It sets a real passphrase and writes a revocation certificate.

```shell
gpg --full-generate-key
```

Recommended answers:

| Prompt | Value |
| --- | --- |
| Kind of key | ECC and ECC, or ECC (sign only) if the key will only sign Git objects |
| Curve | Curve 25519 |
| Expiry | `1y` or `2y`; do not choose a key that never expires |
| Name and address | Real name, and the GitHub noreply address from section 4 |
| Passphrase | A long passphrase, stored in a password manager |

Curve 25519 produces an Ed25519 signing key and, when encryption is selected, a Cv25519 encryption subkey. GitHub accepts Ed25519 signatures.

The interactive command writes a revocation certificate under `~/.gnupg/openpgp-revocs.d/`. Keep a copy with the key backup in section 8. It is the only practical way to mark the key revoked if the passphrase is lost.

### Non-interactive generation

Use this only when the prompts must be scripted. Replace the identity, and do not leave the passphrase empty on a key that will be used in production. An empty passphrase makes any process running as this user able to sign.

```shell
gpg --batch --pinentry-mode loopback \
  --passphrase 'REPLACE-WITH-A-REAL-PASSPHRASE' \
  --quick-generate-key "Your Name <12345678+USERNAME@users.noreply.github.com>" \
  ed25519 sign 2y
```

`sign` creates a signing-only key, which is sufficient for Git. The last argument is the lifetime: `2y` means two years, `1y` means one year, and `never` means the key does not expire. Prefer `1y` or `2y`. Generate the revocation certificate afterwards, using the fingerprint from section 3:

```shell
gpg --output revoke.asc --gen-revoke FINGERPRINT
```

Store `revoke.asc` offline. Anyone who possesses it can revoke the key.

## Add the public key to GitHub

Export the public key and copy it to the clipboard. The email address selects the key here, so the fingerprint is not required for this one command:

```shell
gpg --armor --export 12345678+USERNAME@users.noreply.github.com | pbcopy
```

Open [SSH and GPG keys](https://github.com/settings/keys), choose **New GPG key**, paste the block, and save it. The block begins with `-----BEGIN PGP PUBLIC KEY BLOCK-----`.

Read the fingerprint again before configuring Git. It is the 40 characters under `sec`, not the 16 characters after the slash:

```shell
gpg --list-secret-keys --keyid-format LONG
```

## Configure the local git repo

These settings are local to the repository. Open that repository in the terminal and run the commands there. They are written to `.git/config` and are not applied to other repositories.

```shell
git config --local user.name "Your Name"
git config --local user.email "12345678+USERNAME@users.noreply.github.com"
git config --local user.signingkey FINGERPRINT
git config --local gpg.program "$(which gpg)"
git config --local commit.gpgsign true
```

`FINGERPRINT` is the 40-character value on the line under `sec` in section 3. With the example listing, the command is `git config --local user.signingkey 7C4E1A9B2D8F6053E1C4A7B09D2F6E8A1B3C5D70`. An email address also works, but the fingerprint still selects the correct key if the address is later added to a second key.

Review the result:

```shell
git config --local --list | grep -E 'user\.|commit\.|gpg\.'
```

Create a test commit and verify the signature before pushing:

```shell
git commit --allow-empty -S -m "Test signed commit"
git log --show-signature -1
```

A successful result contains `Good signature`. After the commit is pushed, GitHub should mark it verified. If Git reports `gpg failed to sign the data`, see section 10.

## 8. Back up the key

A lost secret key cannot be recreated from the public key or from GitHub. Make two copies: an encrypted digital copy, and a paper copy that can be reconstructed with `paperkey`.

Export the public key. `paperkey` stores only secret material and needs this file to rebuild the key:

```shell
gpg --armor --export FINGERPRINT > public-key.asc
```

Export the secret key. GnuPG asks for the key passphrase so it can read the secret material. The file remains protected by that same passphrase; it does not ask for a second one.

```shell
gpg --armor --export-secret-keys FINGERPRINT > secret-key.asc
```

Print a compact paper backup:

```shell
gpg --export-secret-keys FINGERPRINT | paperkey --output secret-key-paper.txt
```

Print `secret-key-paper.txt` and store it with `public-key.asc` and the revocation certificate. Do not commit these files to a repository.

To restore from paper, type the printed backup back into a text file and rebuild the secret key before importing it:

```shell
paperkey --pubring public-key.asc --secrets secret-key-paper.txt --output restored-secret.gpg
gpg --import restored-secret.gpg
```

To restore from the digital backup:

```shell
gpg --import secret-key.asc
```

After importing onto a new machine, set ultimate trust for the key if signatures must be reported as fully trusted:

```shell
gpg --edit-key FINGERPRINT
```

At the prompt, enter `trust`, select `5` (ultimate), confirm, and enter `quit`.

## 9. Useful operations

Renew a key before it expires. Set the new lifetime, then export the public key again and upload that updated key to GitHub.

```shell
gpg --quick-set-expire FINGERPRINT 2y '*'
gpg --armor --export FINGERPRINT | pbcopy
```

`FINGERPRINT` is again the 40-character value under `sec`. The duration may be `2y`, `18m`, or an absolute date (`YYYY-MM-DD`). The `'*'` argument extends non-expired subkeys as well. A subkey that has already expired must be renewed from `gpg --edit-key FINGERPRINT` with the `expire` command.

Delete a secret key only after a backup has been tested:

```shell
gpg --delete-secret-keys FINGERPRINT
gpg --delete-keys FINGERPRINT
```

Verify another person's signed commit after importing that person's public key:

```shell
git log --show-signature -1
```

## 10. Troubleshooting

**`gpg: signing failed: No pinentry` or a hang with no dialog.** Confirm `pinentry-program` in `~/.gnupg/gpg-agent.conf` points at `$(brew --prefix)/bin/pinentry-mac`, then run `gpgconf --kill gpg-agent` and retry. GUI clients also require `export GPG_TTY="$(tty)"` in the shell that starts them, or a restart after `~/.zshrc` was changed.

**Git says `error: gpg failed to sign the data`.** From the repository, run `git config --local gpg.program "$(which gpg)"`, then `echo "test" | gpg --clearsign`. If the second command works but Git does not, run the failing commit with `GIT_TRACE=1 git commit -S -m "test"` and inspect the `gpg` invocation.

**The commit is signed but GitHub shows it as unverified.** The address on the key, `user.email`, and the noreply address in GitHub email settings must be identical. Upload the current public key again after any identity or expiry change.

**`Inappropriate ioctl for device`.** `GPG_TTY` is unset. Add the export from section 2 and open a new terminal.

**An old passphrase dialog or a duplicated pinentry line.** `>>` appends. Keep a single `pinentry-program` line, then reload the agent with `gpgconf --kill gpg-agent`.

## 11. Practices worth keeping

- Use a passphrase and a one- or two-year expiry. Extend the key rather than creating a new one for each expiry.
- Keep the revocation certificate offline and separate from the day-to-day machine.
- Treat `secret-key.asc` and the paper backup as confidential. The public key is the only part that belongs on GitHub.
- When setting `user.signingkey`, use the 40-character fingerprint on the line under `sec`. Do not use the 16-character value after the slash, or the last 8 characters of that value.
- Do not generate a production key with an empty passphrase.

## Reference

- GnuPG manual: <https://www.gnupg.org/documentation/>
- GitHub, signing commits: <https://docs.github.com/en/authentication/managing-commit-signature-verification>
- `paperkey`: <https://www.jabberwocky.com/software/paperkey/>
