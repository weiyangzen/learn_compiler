# Research: sources/linux/tools/testing/selftests/futex/functional/futex_wait_wouldblock.c

## Purpose
Checks that futex wait APIs return `EWOULDBLOCK` when the futex value does not match the expected value.

## Important APIs/Data Structures
Uses `futex_wait`, `futex_waitv`, `struct futex_waitv`, and short timeout constants.

## Control Flow
Calls classic futex wait with expected `f1 + 1`, then calls waitv with the same mismatch and absolute monotonic timeout, expecting immediate `EWOULDBLOCK`.

## Dependencies
Requires futex syscall, futex waitv syscall, clock APIs, and kselftest harness.

## Integration Points
Part of functional suite coverage for nonblocking mismatch behavior.

## Risks
waitv support may be missing on older kernels. The tests depend on errno after syscall failure.

## Test/Build Signals
Pass lines for `futex_wait` and `futex_waitv`; fail if the call succeeds or returns a different errno.
