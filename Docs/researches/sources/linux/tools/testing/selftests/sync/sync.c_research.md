# Research: sources/linux/tools/testing/selftests/sync/sync.c

## Purpose
`sync.c` is the shared userspace helper layer for the sync selftests. It wraps Linux `sync_file` ioctls and the debugfs `sw_sync` testing interface so the individual test files can create timelines, create fences, merge fences, poll for completion, and inspect fence status without duplicating ioctl plumbing.

## Important APIs/Data Structures
The file defines local `struct sw_sync_create_fence_data` and ioctl numbers `SW_SYNC_IOC_CREATE_FENCE` and `SW_SYNC_IOC_INC`. Public helpers exported through `sync.h` include `sync_wait()`, `sync_merge()`, `sync_fence_size()`, and `sync_fence_count_with_status()`. Public helpers exported through `sw_sync.h` include timeline and fence create/destroy/validate/increment routines. Internally, `sync_file_info()` allocates `struct sync_file_info` and optional `struct sync_fence_info` arrays for `SYNC_IOC_FILE_INFO`.

## Control Flow
Fence waiting is a one-call `poll()` on `POLLIN | POLLERR`. Merge fills `struct sync_merge_data`, calls `SYNC_IOC_MERGE` on the first fence fd, and returns the merged fence fd from the kernel. Fence introspection first issues `SYNC_IOC_FILE_INFO` to learn `num_fences`, allocates a fence-info array, then calls the ioctl again to populate it. sw_sync helpers open `/sys/kernel/debug/sync/sw_sync`, send increment/create-fence ioctls, validate fds with `fcntl(F_GETFD)`, and close valid fds.

## Dependencies
This code depends on Linux headers `linux/sync_file.h`, local `sync.h` and `sw_sync.h`, debugfs sw_sync support, and libc calls `open`, `close`, `poll`, `ioctl`, `calloc`, `free`, `strncpy`, and `fcntl`.

## Integration Points
All sync test cases call these helpers rather than issuing raw ioctls. `sync_test.c` checks the debugfs path before running tests, and the stress tests rely heavily on `sync_merge()` and status counting.

## Risks
The helper returns `0` for `sync_fence_size()` on info-query failure, which can mask a query error as an empty fence. `sync_fence_count_with_status()` returns `-1` on failure, so callers comparing to exact counts must avoid treating negative values as ordinary counts. The code assumes the kernel ABI layout and the debugfs sw_sync node are present.

## Test/Build Signals
Successful build requires the sync selftest objects and kernel headers exposing `SYNC_IOC_*`. Runtime pass signals are kselftest results from `sync_test`, but tests skip if `/sys/kernel/debug/sync/sw_sync` is missing or inaccessible.
