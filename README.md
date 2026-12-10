# GO Switch — experimental LiveContainer modification

Status: experimental; see GitHub Actions for compilation results. Installation and device operation require verification. This is not a game client and includes no game IPA, credentials, or authentication automation.

## Source and license

Based on https://github.com/LiveContainer/LiveContainer at commit `5e25b29094b47cce3112de078d5cf63ac363bb8d` (5 December 2026). Upstream license: GNU AGPL v3, retained in LICENSE. GO Switch modifications dated 10 December 2026 are under that license. Preserve all upstream/submodule notices, including litehook's MIT notice. The full corresponding source must accompany distributed builds. The CI artifact contains the patched source, dependencies, license and build instructions.

## Changes

- Dedicated GO Switch tab, app picker, searchable lazy profile list, favourites first, favourites-only filter.
- Existing data folders appear automatically. Add creates a native LiveContainer folder with an unused per-app keychain group, capped at upstream's 128 containers per app. No fixed UI profile limit below that cap.
- Rename changes only GO Switch display metadata. It never renames or moves a session folder.
- Launch sends the upstream `livecontainer-launch` URL internally, selecting `bundle-name` and `container-folder-name`. Apps handles authentication, launch errors and delegates.
- Hidden and locked apps remain in the original Apps interface. GO Switch does not unlock them.
- Apps, Sources, Tweaks, Settings, extensions, bundle IDs, entitlement declarations and container engine are retained. Plain packaging follows upstream's non-SideStore layout.
- No new networking, login automation, game instrumentation, credential access, VPN, location changes or security bypasses.

## Build without a local Mac/Xcode installation

The repository at https://github.com/v-p-dev-code/GOSwitch contains a pinned-source recipe: workflow + patch. GitHub checks out the public upstream commit with recursive submodules, applies the patch and archives the original LiveContainer scheme on the upstream Xcode runner. It builds only the plain AltStore Classic variant. No Apple signing secret or game IPA is required to compile an unsigned package.

Open the repository's Actions tab, select **Build GO Switch**, then **Run workflow**. Pushes to main also trigger the build. Download **GO-Switch-build** from a successful run. It contains `GOSwitch.ipa`, `GOSwitch-source.zip`, `SHA256SUMS.txt`, and `verification.json`. An artifact ZIP itself is not the IPA: extract it first.

The packaging check verifies ZIP integrity, expected plist identity, arm64 executable header, extensions and absence of bundled SideStore. It does not verify signing, installation, session correctness or game compatibility. `GOSwitch.ipa` is unsigned and needs AltStore to sign it before installation. GitHub account Actions availability, macOS minutes and permissions may limit cloud execution.

For the complete source ZIP, initialize a Git repository before building (the upstream Xcode version script expects Git): `git init`, `git add .`, `git -c user.name=Builder -c user.email=builder@example.invalid commit -m Source`. From the source root, run `bash GOSwitch/scripts/build.sh`. Bundled litehook source is already included; do not replace it with an unpinned version.

## Preserve the existing installation

Do not uninstall LiveContainer. First use upstream's backup/export facilities for app data and record your current LiveContainer version and signing identity. No procedure here exports or reads credentials, and app-data backups may not preserve keychain sessions.

GO Switch retains `com.kdt.livecontainer`, URL schemes and app groups to make an in-place update possible. AltStore's actual signed app identifier and developer team must match the existing installation. This is an intended update path, not a tested preservation guarantee. A separately signed identity creates separate storage and cannot automatically see the old profiles. Do not overwrite your working setup unless you have a recoverable backup and can restore the original LiveContainer build. Sozo and other guests continue to use Apps; standalone ManicEMU remains separately installed.

## First device checks

1. Confirm the build succeeds and SHA256 checksums match the downloaded files.
2. Keep extensions when signing with AltStore. Confirm the install is an update with the intended existing identity.
3. Confirm existing apps/data folders remain visible before adding anything.
4. Select Pokémon GO in GO Switch. Launch your first existing profile; verify the expected account visually in-game. Close the game completely, reopen GO Switch and repeat for the second profile. Login normally if prompted.
5. Check add, rename, favourite, search, persistence after restarting, and normal launch of another guest through Apps. Add creates an empty session, not a logged-in account.
6. Test switching with the game fully closed first. Switching while still running, Google login, iPhone 15 Pro compatibility of this modified build and long-term session persistence remain unverified.
7. Test native locks/hidden apps, deep links, launch failure messages, refresh/signing and backup/restore before trusting the modification for daily use.

The user's original two-PTC-session test was on stock LiveContainer. It is evidence for that setup only; it does not prove this modified build works. GO Switch cannot guarantee compatibility or account outcomes.
