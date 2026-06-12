# Research: sources/linux/tools/testing/selftests/filesystems/statmount/listmount_test.c

## Purpose
This kselftest verifies `listmount()` ordering in forward and reverse modes.

## Important APIs/Data Structures
It uses `LISTMNT_BUFFER` as the page size for repeated list calls and defines `LISTMOUNT_REVERSE` if missing. Mount ids are stored in a small `uint64_t list[]` buffer.

## Control Flow
`listmount_forward` repeatedly calls `listmount(LSMT_ROOT, ..., flags=0)` using the previous id as cursor and asserts each returned batch is increasing. `listmount_backward` does the same with `LISTMOUNT_REVERSE` and asserts decreasing order.

## Dependencies
It depends on `statmount.h` syscall wrappers, `LSMT_ROOT`, and kselftest harness macros.

## Integration Points
This is a focused ordering smoke test for the broader statmount/listmount syscall family.

## Risks
The test validates ordering inside each returned batch and cursor progression, but it does not independently verify the complete mount set.

## Test/Build Signals
Passing output contains `listmount_forward` and `listmount_backward` cases.
