# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_exec_helper.c

## Purpose
Provides a tiny executable helper for pidfd tests that need a stable process image which blocks until signaled.

## Important APIs/Data Structures
Contains only `main()`, using `pause()`, `_exit(EXIT_FAILURE)`, and `_exit(EXIT_SUCCESS)`.

## Control Flow
The process calls `pause()`. If `pause()` returns, it exits failure; otherwise it remains blocked until a signal terminates or interrupts it.

## Dependencies
Depends on libc `pause()` and process signal behavior.

## Integration Points
Built as `TEST_GEN_PROGS_EXTENDED` by the pidfd Makefile for tests that exec a helper and then operate on its pidfd.

## Risks
Any caught or ignored signal that makes `pause()` return causes failure. The helper intentionally has no protocol beyond signal behavior.

## Test/Build Signals
Build success produces `pidfd_exec_helper`. Runtime tests expect it to remain paused until externally signaled.
