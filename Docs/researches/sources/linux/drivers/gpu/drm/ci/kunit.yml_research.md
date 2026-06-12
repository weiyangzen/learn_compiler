# Research: sources/linux/drivers/gpu/drm/ci/kunit.yml

## Purpose
This CI fragment defines KUnit jobs for DRM tests on arm32, arm64, and x86_64.

## Important APIs/Data Structures
- `.kunit-packages` installs LLVM tools shared by all KUnit jobs.
- `.kunit-base` sets stage, timeout, shallow clone, and script path.
- `kunit:arm32`, `kunit:arm64`, and `kunit:x86_64` extend architecture build templates and install matching QEMU packages.

## Control Flow
Each job installs LLVM and the architecture-specific QEMU system package, then runs `drivers/gpu/drm/ci/kunit.sh`. The build architecture comes from the inherited `.build:*` template.

## Dependencies
It depends on `build.yml` architecture templates, package availability for `qemu-system-arm`, `qemu-system-aarch64`, and `qemu-system-x86`, and the KUnit shell script.

## Integration Points
`gitlab-ci.yml` includes this file and declares the `kunit` stage. The jobs provide fast virtual test coverage separate from LAVA hardware tests.

## Risks
QEMU package names and LLVM version variables can drift with container updates. The 30 minute timeout may be tight if KUnit build time grows. Failures depend on inherited architecture variables from the build templates.

## Test/Build Signals
Signals are scheduled `kunit:*` jobs, successful dependency installation, and KUnit pass/fail output from `kunit.sh`.
