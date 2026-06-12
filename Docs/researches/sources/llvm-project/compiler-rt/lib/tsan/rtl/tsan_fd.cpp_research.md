# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_fd.cpp

## Purpose
Tracks synchronization and race-report metadata associated with file descriptors and IO operations in TSan.

## Important APIs/Data Structures
Important structures are `FdSync`, `FdDesc`, `FdContext`; APIs include `FdInit`, acquire/release/access/close/create/dup/socket/poll handlers, `FdLocation`, `FdOnFork`, `File2addr`, and `Dir2addr`.

## Control Flow
The runtime lazily allocates a two-level fd table in user memory, assigns sync objects by fd kind, performs acquire/release operations around IO, models fd lifetime races with memory accesses on descriptors, and stores creation/close stack metadata for reports.

## Dependencies
Depends on sanitizer atomics, TSan interceptors/runtime, user allocator, memory access/reset APIs, and TSan flags such as `io_sync`.

## Integration Points
Called by POSIX interceptors to model synchronization implied by pipes, sockets, files, epoll/poll, and fd duplication/close.

## Risks
The fd table caps descriptors at 1,048,576. Some close/create calls are not intercepted, so reset logic intentionally avoids stale false positives. IO synchronization semantics are configurable and approximate.

## Test/Build Signals
Runtime signals include fd-related race locations in reports, correct `FdLocation` lookup, and tests covering open/close/dup/pipe/socket synchronization.
