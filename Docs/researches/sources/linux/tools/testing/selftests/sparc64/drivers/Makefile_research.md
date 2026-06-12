# Research: sources/linux/tools/testing/selftests/sparc64/drivers/Makefile

## Purpose
This Makefile builds and registers the sparc64 ADI driver selftest.

## Important APIs/data structures
- Sets `INCLUDEDIR := -I.` and augments `CFLAGS` with warnings, optimization, and debug info.
- Declares `TEST_GEN_FILES := adi-test`.
- Declares `TEST_PROGS := drivers_test.sh`.
- Includes `../../lib.mk`.
- Provides an explicit `$(OUTPUT)/adi-test: adi-test.c` target.

## Control flow
The Makefile declares the generated test binary and shell driver, then delegates ordinary build/run/install behavior to the kselftest library make rules.

## Dependencies
It depends on the local `adi-test.c`, sparc64 compilation support, the common kselftest make rules, and runtime availability of the ADI driver.

## Integration points
The parent sparc64 Makefile recurses into this directory and copies `drivers_test.sh` to the output tree. `drivers_test.sh` loads the kernel module and runs `adi-test`.

## Risks
The explicit target is empty and relies on `lib.mk` defaults; changes in common rules could affect how `adi-test` is built. This test is meaningful only on sparc64 systems with ADI support.

## Test/build signals
Successful build emits `adi-test`. Runtime signal is `drivers_test.sh` printing module status and `adi-test` reporting kselftest pass/fail lines.
