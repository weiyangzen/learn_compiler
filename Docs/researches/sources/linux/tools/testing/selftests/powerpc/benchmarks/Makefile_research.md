# Research: sources/linux/tools/testing/selftests/powerpc/benchmarks/Makefile

## Purpose
Builds PowerPC microbenchmark-style selftests for syscall, context switch, fork/vfork/exec/thread, futex, time, and mmap costs.

## Important APIs/Data Structures
`TEST_GEN_PROGS` lists runnable benchmark binaries; `TEST_GEN_FILES` builds `exec_target` for the fork benchmark; `TEST_FILES` installs settings; `CFLAGS += -O2` requests optimized measurement code.

## Control Flow
Generic kselftest make rules compile the listed C files and install settings. `exec_target` is built as a helper rather than a directly run test.

## Dependencies
Depends on parent `lib.mk`, PowerPC `flags.mk`, the C benchmark sources, and compiler support for their inline assembly/Altivec usage.

## Integration Points
Integrated as the `benchmarks` child suite under the top-level PowerPC selftests.

## Risks
Microbenchmarks can pass build/run while producing environment-dependent numbers; optimization flags matter for meaningful output.

## Test/Build Signals
Build signal is creation of all listed binaries. Runtime signal is each benchmark printing timing/iteration data and exiting successfully.
