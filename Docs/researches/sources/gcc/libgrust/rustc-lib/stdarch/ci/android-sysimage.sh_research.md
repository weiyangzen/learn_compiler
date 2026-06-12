# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/android-sysimage.sh

## Purpose
Extracts Android runtime linkers and core shared libraries from a downloaded system image into `/system` so Android executables can run directly or under qemu in CI.

## Important APIs/data structures
- `main(arch, name)` shell function
- Download base URL `https://dl.google.com/android/repository/sys-img/android`
- `e2cp` extraction of `linker`/`linker64`, `libdl.so`, `libc.so`, `libm.so`
- Branch on 64-bit vs non-64-bit architectures

## Control flow
The script installs `e2tools`, creates a temp directory, downloads and unpacks the named system-image archive, locates `system.img`, creates destination directories under `/system`, copies the linker and minimal C runtime libraries out of the image based on architecture width, purges `e2tools`, and removes the temp directory.

## Dependencies
- Requires `apt-get`, `curl`, `unzip`, `find`, and `e2tools`.
- Depends on Android system-image archive structure containing `system.img`.

## Integration points
- Supports Android execution environments used by the broader CI scripts.
- Bridges raw Android system images into a minimal runtime filesystem layout usable by tests.

## Risks
- Highly dependent on archive layout and library paths inside `system.img`.
- Mutates `/system`, so it assumes a controlled CI/container environment.
- Cleanup and package install/remove steps add operational fragility.

## Test/build signals
- Successful extraction is a prerequisite signal for Android binary execution under emulation-like environments.
- Failures surface as missing linker/runtime errors in later steps.
