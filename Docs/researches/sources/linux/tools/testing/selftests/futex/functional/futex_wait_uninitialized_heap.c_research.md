# Research: sources/linux/tools/testing/selftests/futex/functional/futex_wait_uninitialized_heap.c

## Purpose
Tests that waiting on zero-filled anonymous heap memory with mismatched expected value returns immediately rather than blocking.

## Important APIs/Data Structures
Uses anonymous `mmap`, global `buf`, child state flags, and `futex_wait`.

## Control Flow
Maps one page, starts a thread that calls `futex_wait(buf, 1, NULL, 0)`, sleeps five seconds, and fails if the child stayed blocked or recorded an unexpected error.

## Dependencies
Requires pthreads, mmap, futex syscall, and kselftest harness.

## Integration Points
Functional regression for zero-page/uninitialized memory futex handling.

## Risks
Uses sleep-based detection instead of joining, so a stalled child leaves process state until exit.

## Test/Build Signals
Failure messages identify child blocking or unexpected futex errors; success is implicit harness completion.
