# Research: sources/linux/tools/testing/selftests/timens/Makefile

## Purpose
Defines the time namespace selftest binaries and extended performance helper.

## Important APIs/Data Structures
Declares `TEST_GEN_PROGS` for namespace behavior tests, `TEST_GEN_PROGS_EXTENDED := gettime_perf`, `CFLAGS := -Wall -Werror -pthread`, `LDLIBS := -lrt -ldl`, and includes `../lib.mk`.

## Control Flow
The common selftest build compiles the listed C programs; extended targets are built but not always part of the default runtime set.

## Dependencies
Depends on pthreads, realtime library, dynamic loader library, Linux time namespace headers/syscalls, and kselftest common make rules.

## Integration Points
Connects all `timens` C files in this work item to the kselftest runner.

## Risks
Strict `-Werror` can turn compiler warning drift into build failures; runtime tests need namespace permissions and kernel time namespace support.

## Test/Build Signals
Build signal is all `TEST_GEN_PROGS` compiling; runtime signal is TAP-style kselftest output from each binary.
