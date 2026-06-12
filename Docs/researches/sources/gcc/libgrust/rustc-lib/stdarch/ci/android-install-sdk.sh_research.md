# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/android-install-sdk.sh

## Purpose
Bootstraps the Android SDK tools, accepts licenses non-interactively, installs emulator/platform components, and creates an AVD for a requested architecture.

## Important APIs/data structures
- Shell `case` mapping from input arch to Android ABI
- Download URL for `sdk-tools-linux-3859397.zip`
- `sdkmanager` calls for licenses, emulator, platform-tools, Android 24 platform, and default system images
- `avdmanager create avd --name "${1}" --package "system-images;android-24;default;$abi"`

## Control flow
The script creates an SDK directory, downloads and unzips the tools, maps the requested architecture to an ABI, exits on invalid input, accepts licenses via `yes | sdkmanager`, installs required components, and creates an AVD with a piped `no` response to avoid custom hardware profile prompts.

## Dependencies
- Requires `curl`, `unzip`, Java-compatible Android SDK tools, and network access.
- Depends on legacy SDK tools packaging and Android 24 system images.

## Integration points
- Supports Android emulator-based testing flows in CI.
- Produces both SDK contents and a named AVD consumed by subsequent Android test execution.

## Risks
- Hard-coded tool versions and `--no_https` usage are brittle.
- License acceptance and emulator provisioning are common CI failure points.
- Only a limited architecture set is supported.

## Test/build signals
- Successful execution indicates SDK/emulator prerequisites are installed.
- Failure blocks downstream Android runtime tests entirely.
