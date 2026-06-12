# Research: sources/llvm-project/libcxx/utils/ci/build-picolibc.sh

## Purpose
Downloads and builds a pinned picolibc for bare-metal Arm libc++ CI configurations.

## Important APIs/Data Structures
CLI options --build-dir, --install-dir, --target; picolibc_commit; generated meson-cross-build.txt.

## Control Flow
After argument validation, it downloads a pinned zip, unpacks it, writes a Meson cross file using CC/LLVM tools and the target triple, creates a Python venv, installs Meson 1.9.0, configures picolibc, and installs it.

## Dependencies
Depends on curl, unzip, python3 venv/pip, meson, llvm-ar/as/strip, lld, CC, and network access to GitHub.

## Integration Points
Called by run-buildbot armv7m-picolibc configurations before building compiler-rt and libc++ against picolibc.

## Risks
Network and pinned commit availability are external risks. The cross file hardcodes Arm little-endian soft-float assumptions.

## Test/Build Signals
Signals are Meson setup/install success and later libc++ bare-metal runtime test success.
