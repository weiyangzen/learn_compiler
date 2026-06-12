# Research: sources/linux/tools/testing/selftests/firmware/Makefile

## Purpose
Builds and packages firmware loader selftests.

## Important APIs/Data Structures
Sets `CFLAGS = -Wall -O2`, declares `fw_run_tests.sh` as `TEST_PROGS`, firmware shell helpers as `TEST_FILES`, and `fw_namespace` as `TEST_GEN_FILES`.

## Control Flow
The kselftest `../lib.mk` rules build the C namespace helper and install/copy the shell scripts.

## Dependencies
Depends on kselftest make infrastructure and a compiler for `fw_namespace.c`.

## Integration Points
Connects firmware loader scripts and the namespace helper into the selftest build/run system.

## Risks
Only `fw_run_tests.sh` is the direct test program; helper scripts must be installed beside it or runtime sourcing/execution fails.

## Test/Build Signals
Successful build creates `fw_namespace`; runtime execution starts at `fw_run_tests.sh`.
