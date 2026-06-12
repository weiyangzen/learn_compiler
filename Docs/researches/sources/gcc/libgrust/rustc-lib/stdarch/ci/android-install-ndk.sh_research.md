# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/android-install-ndk.sh

## Purpose
Downloads Android NDK r15b and creates a standalone toolchain for a requested architecture inside CI or Docker environments.

## Important APIs/data structures
- Shell `case` mapping from input arch to NDK arch name
- Download URL for `android-ndk-r15b-linux-x86_64.zip`
- `make_standalone_toolchain.py --unified-headers --install-dir /android/ndk-${1} --arch ... --api 24`

## Control flow
The script enables `set -ex`, downloads and unpacks the NDK zip, normalizes a few architecture names (`aarch64` to `arm64`, `i686` to `x86`), invokes the NDK toolchain builder, and then removes the downloaded archive and unpacked tree.

## Dependencies
- Requires `curl`, `unzip`, Python support for the NDK toolchain script, and network access.
- Depends on the legacy NDK r15b layout.

## Integration points
- Used by Android-target CI/docker flows to provision cross-compilation toolchains.
- Produces toolchain directories under `/android/ndk-*` that later scripts can consume.

## Risks
- Relies on an old NDK release and hard-coded API level 24.
- Network or upstream archive changes would break provisioning.
- Architecture normalization is incomplete by design and assumes a small known target set.

## Test/build signals
- Successful completion signals Android cross-toolchain provisioning worked.
- Failures usually precede any Rust build/test execution for Android targets.
