# Research: sources/linux/tools/testing/selftests/ublk/Makefile

## Purpose
This Makefile builds the ublk userspace test utility and registers the ublk shell test matrix with kselftest.

## Important APIs and Data Structures
It sets optimized CFLAGS, optional `-Werror`, links with `-lpthread -lm -luring`, lists many `TEST_PROGS`, copies `settings`, builds extended programs `kublk` and `metadata_size`, and defines `check`, `run_<group>`, and `run_all` targets with optional parallelism via `JOBS`.

## Control Flow
The standard build compiles `kublk` from all C files except `metadata_size.c`, builds `metadata_size` separately, and uses inherited `lib.mk` rules for tests. Group targets derive group names from `test_<group>_<num>.sh` and run sequentially or with `xargs -P`.

## Dependencies
It depends on liburing, pthreads, math library, Linux ublk headers under `usr/include`, shell scripts, and common kselftest `lib.mk`.

## Integration Points
It is the central integration point for ublk selftests, tying the C ublk server/control utility to the shell scenario tests.

## Risks
The generated group list includes tests beyond this work item. Parallel mode uses `|| true`, so aggregate status handling differs from sequential kselftest output. Missing liburing or kernel headers breaks builds.

## Test/Build Signals
Successful build emits `kublk` and `metadata_size`. `make check` runs shellcheck. `make run_<group> JOBS=N` and `run_all` exercise selected scripts.
