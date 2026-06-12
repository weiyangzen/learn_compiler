# Research: sources/linux/tools/testing/selftests/futex/functional/Makefile

## Purpose
Builds all futex functional test binaries and the local runner.

## Important APIs/Data Structures
Sets include paths, pthread/time64 flags, optional libnuma feature macro, `LDLIBS`, local headers, and `TEST_GEN_PROGS` for wait, requeue, waitv, NUMA, private hash, and robust-list tests.

## Control Flow
Detects libnuma version through `pkg-config`, conditionally adds `-lnuma`, then includes `../../lib.mk`.

## Dependencies
Requires pthreads, realtime library, kernel headers, optional libnuma 2.0.18+, and kselftest infrastructure.

## Integration Points
Consumes futex helper headers in `../include` and produces programs invoked by `functional/run.sh`.

## Risks
Feature macro value changes compile paths in `futex_numa_mpol.c`. Missing pkg-config/libnuma reduces test coverage rather than breaking all builds.

## Test/Build Signals
Build emits every program listed in `TEST_GEN_PROGS`; optional MPOL subtests skip when libnuma is insufficient.
