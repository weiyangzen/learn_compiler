# Research: sources/linux/tools/testing/selftests/powerpc/dscr/dscr_explicit_test.c

## Purpose
Tests explicit per-thread DSCR programming through problem/privileged SPR access under concurrent workloads.

## Important APIs/Data Structures
Defines `dscr_explicit_lockstep_thread`, `dscr_explicit_lockstep_test`, `struct random_thread_args`, `dscr_explicit_random_thread`, `dscr_explicit_random_test`, and harness `main`.

## Control Flow
Threads set explicit DSCR values, synchronize or randomize iterations, read back values, and ensure per-thread explicit settings remain stable despite concurrency.

## Dependencies
Depends on `dscr.h`, pthreads, semaphores, scheduler APIs, and PowerPC SPR access.

## Integration Points
Covers per-thread DSCR state as distinct from the global default tested elsewhere.

## Risks
Thread migration and scheduling can expose kernel save/restore bugs. Test reliability depends on correct barriers and semaphores.

## Test/Build Signals
Harness pass confirms explicit DSCR values were preserved. Failures report mismatches from thread-local DSCR reads.
