# Research: sources/linux/tools/testing/selftests/mqueue/Makefile

## Purpose
This Makefile builds the POSIX message queue open-behavior and performance selftests.

## Important APIs/Data Structures
- Adds optimization CFLAGS with `CFLAGS += -O2`.
- Links with `LDLIBS = -lrt -lpthread -lpopt`.
- Declares `TEST_GEN_PROGS := mq_open_tests mq_perf_tests`.
- Includes `../lib.mk`.

## Control Flow
- Standard kselftest rules compile both C programs and link required realtime, pthread, and popt libraries.

## Dependencies
- Requires librt for mqueue APIs, pthreads for performance tests, and popt for CLI parsing in `mq_perf_tests`.
- Runtime requires POSIX mqueue support and root for most sysctl/rlimit modifications.

## Integration Points
- Registers both mqueue binaries as generated kselftest programs.

## Risks
- Missing `libpopt` development files will break build of `mq_perf_tests`.
- Runtime tests alter `/proc/sys/fs/mqueue` knobs and must restore them correctly.

## Test/Build Signals
- Successful build yields `mq_open_tests` and `mq_perf_tests`.
- Runtime pass/fail is primarily printed by the programs rather than TAP-style harness lines.
