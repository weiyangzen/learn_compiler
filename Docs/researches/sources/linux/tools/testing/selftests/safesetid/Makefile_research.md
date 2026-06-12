# Research: sources/linux/tools/testing/selftests/safesetid/Makefile

## Purpose
Builds and registers the SafeSetID LSM selftest binary and wrapper script.

## Important APIs/Data Structures
Sets `CFLAGS = -Wall -O2`, links `LDLIBS = -lcap`, declares `TEST_PROGS := safesetid-test.sh`, and `TEST_GEN_FILES := safesetid-test`.

## Control Flow
The makefile delegates compilation, install, and run rules to `../lib.mk` after declaring the generated binary and wrapper.

## Dependencies
Depends on libcap development headers/libraries and the generic kselftest make framework.

## Integration Points
Links `safesetid-test.c` and runs it through `safesetid-test.sh` so root checks can produce kselftest skip semantics.

## Risks
Systems without libcap cannot build this test. Runtime prerequisites such as securityfs and CONFIG_SAFESETID are not checked at build time.

## Test/Build Signals
Build signal is successful creation of `safesetid-test`; runtime is driven by the wrapper script.
