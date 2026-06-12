# Research: sources/linux/tools/testing/selftests/mount_setattr/Makefile

## Purpose
This Makefile builds the `mount_setattr_test` kselftest binary.

## Important APIs/Data Structures
- Sets debug and warning CFLAGS with kernel header includes and pthread support: `-g $(KHDR_INCLUDES) -Wall -O2 -pthread`.
- Adds `../filesystems/wrappers.h` to `LOCAL_HDRS`.
- Declares `TEST_GEN_PROGS := mount_setattr_test`.
- Includes `../lib.mk`.

## Control Flow
- Standard kselftest build compiles `mount_setattr_test.c` into a generated test program.
- Clean/install/run behavior is delegated to `../lib.mk`.

## Dependencies
- Requires pthread-capable compiler/linker setup and kernel UAPI headers.
- Depends on filesystem wrapper helpers used by the C test.

## Integration Points
- Places `mount_setattr_test` into the selftests generated-program set for execution by kselftest.

## Risks
- Missing or stale kernel headers can break syscall or flag definitions despite local fallbacks.
- The test needs substantial runtime privileges and namespace support even though build is simple.

## Test/Build Signals
- Successful build produces `mount_setattr_test`.
- Runtime pass/fail comes from `kselftest_harness` inside the binary.
