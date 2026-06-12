# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/Makefile

## Purpose
Builds the livepatch selftest kernel modules through kbuild.

## Important APIs/Data Structures
Defines `TESTMODS_DIR`, `KDIR`, and `obj-m` entries for all livepatch test modules.

## Control Flow
The `modules` target invokes `make -C $(KDIR) modules KBUILD_EXTMOD=$(TESTMODS_DIR)` if `KDIR` exists; `clean` similarly delegates to kbuild clean.

## Dependencies
Depends on a configured kernel build directory, kbuild, and all listed module source files.

## Integration Points
Called from the parent livepatch Makefile via `TEST_GEN_MODS_DIR`.

## Risks
If `KDIR` is missing, build and clean silently skip their kbuild command, while runtime scripts later skip when modules cannot be compiled.

## Test/Build Signals
Successful build creates `.ko` files under `test_modules`; clean removes kbuild artifacts.
