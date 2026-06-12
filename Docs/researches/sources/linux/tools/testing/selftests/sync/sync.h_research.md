# Research: sources/linux/tools/testing/selftests/sync/sync.h

## Purpose
`sync.h` is the public header for generic sync-file helper functions used by the sync selftest suite. It separates fence-file operations from the sw_sync timeline API declared in `sw_sync.h`.

## Important APIs/Data Structures
The header defines fence status constants `FENCE_STATUS_ERROR`, `FENCE_STATUS_ACTIVE`, and `FENCE_STATUS_SIGNALED`, matching sync-file status values used by the tests. It declares `sync_wait(int fd, int timeout)`, `sync_merge(const char *name, int fd1, int fd2)`, `sync_fence_size(int fd)`, and `sync_fence_count_with_status(int fd, int status)`.

## Control Flow
There is no runtime control flow in this header. It establishes the function and status contracts consumed by allocation, wait, merge, and stress tests.

## Dependencies
The header has only an include guard and does not include system headers. Implementations live in `sync.c`; callers usually include it together with `sw_sync.h` and `synctest.h`.

## Integration Points
Every sync test source includes this header to wait on fences, merge fence fds, and count active or signaled sync points. The status constants are used directly in assertions.

## Risks
The constants are duplicated local knowledge of kernel/user ABI semantics. If sync-file status values changed, assertions would become misleading. The header does not document negative return behavior, so callers must know from `sync.c` that count queries can fail.

## Test/Build Signals
Compile success confirms declarations match the helper implementation. Runtime validation is indirect through all `sync_test` cases that use these APIs.
