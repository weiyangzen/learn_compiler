# Research: sources/linux/tools/testing/selftests/sched/Makefile

## Purpose
Builds the scheduler core-scheduling prctl selftest.

## Important APIs/Data Structures
Adds clang-specific `-no-integrated-as` when clang is detected, sets optimized warning/debug CFLAGS with kernel header includes and rpath, links pthread, and declares `cs_prctl_test` as both generated file and test program.

## Control Flow
After compiler flag setup, all build/run/install behavior is delegated to `../lib.mk`.

## Dependencies
Depends on the kselftest make framework, pthreads, kernel headers, and a compiler that can build clone/prctl test code.

## Integration Points
Connects `cs_prctl_test.c` to the sched selftest collection.

## Risks
Compiler detection is string-based and may miss nonstandard clang names. Runtime kernel support for `PR_SCHED_CORE` is not visible at build time.

## Test/Build Signals
Build success yields `cs_prctl_test`; runtime pass is determined by the binary exit status.
