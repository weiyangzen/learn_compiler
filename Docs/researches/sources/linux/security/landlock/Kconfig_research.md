# Research: sources/linux/security/landlock/Kconfig

## Purpose
Defines the Landlock LSM configuration option and its optional KUnit tests. Landlock is presented as an unprivileged sandboxing mechanism driven by dedicated syscalls.

## Important APIs and Data Structures
- `SECURITY_LANDLOCK` depends on `SECURITY` and selects `SECURITY_NETWORK` and `SECURITY_PATH`.
- `SECURITY_LANDLOCK_KUNIT_TEST` depends on built-in KUnit and Landlock, defaults to `KUNIT_ALL_TESTS`, and documents the Landlock KUnit command.

## Control Flow
Kconfig enables the Landlock object build when `SECURITY_LANDLOCK=y`. The help text reminds users that enabling the config is not enough; `landlock,` must be in `CONFIG_LSM` to enable it at boot.

## Dependencies
Depends on the LSM framework, network hooks, path hooks, and KUnit for optional tests.

## Integration Points
Controls `security/landlock/Makefile` object inclusion and whether KUnit test blocks in Landlock C files compile.

## Risks
Landlock can be compiled but inactive if omitted from `CONFIG_LSM`. KUnit tests require `KUNIT=y`, not module-only KUnit. Selecting path and network hook support is required for the enforcement files in this subset.

## Test/Build Signals
Build with `CONFIG_SECURITY_LANDLOCK=y`; run `./tools/testing/kunit/kunit.py run --kunitconfig security/landlock` when `CONFIG_SECURITY_LANDLOCK_KUNIT_TEST=y`.
