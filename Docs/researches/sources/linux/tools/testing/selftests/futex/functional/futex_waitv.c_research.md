# Research: sources/linux/tools/testing/selftests/futex/functional/futex_waitv.c

## Purpose
Tests `futex_waitv()` across private and shared futex arrays plus invalid argument cases.

## Important APIs/Data Structures
Defines `NR_FUTEXES=30`, global `struct futex_waitv waitv[]`, `futexes[]`, helper `waiterfn`, and uses `u64_to_ptr`.

## Control Flow
Initializes arrays of waiters, starts a waiter thread, wakes the last futex, and checks returned index. Shared mode uses SysV shared memory. Additional tests call waitv with missing `FUTEX_32`, unaligned address, null address/list, and invalid clock ID.

## Dependencies
Requires pthreads, futex waitv support, SysV shared memory, and kselftest harness.

## Integration Points
Functional runner coverage for the futex2 wait-many syscall.

## Risks
Some invalid tests compare return value to `EINVAL` rather than checking `errno`, which can under-detect failures. Shared memory segments are detached but not explicitly removed.

## Test/Build Signals
Harness pass/fail messages identify private/shared waitv and invalid argument handling.
