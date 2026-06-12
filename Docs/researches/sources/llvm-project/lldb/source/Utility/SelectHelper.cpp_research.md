# Research: sources/llvm-project/lldb/source/Utility/SelectHelper.cpp

## Purpose
Provides a portable helper around `select()` for read/write/error readiness tracking with timeout handling. It abstracts platform differences for file descriptor limits and Apple unlimited select support.

## Important APIs/Data Structures
`SelectHelper` owns `m_fd_map`, whose entries track requested read/write/error sets and resulting readiness flags. Public APIs include `SetTimeout`, `FDSetRead`, `FDSetWrite`, `FDSetError`, `FDIsSetRead`, `FDIsSetWrite`, `FDIsSetError`, and `Select`.

## Control Flow
Callers register file descriptors and optional timeout. `Select` prepares each entry, validates descriptor limits, builds fd_sets only for requested directions, computes relative timeouts from an absolute end time, calls `::select`, retries on `EINTR`, returns timeout status on zero readiness, and records readiness bits after success.

## Dependencies
Depends on LLDB `Status`, `LLDBAssert`, socket typedefs, LLVM `DenseMap`, chrono, optional, and platform headers (`winsock2.h` or POSIX select/time headers).

## Integration Points
Network, process, and communication code can use this to wait on sockets or descriptors while retrieving results through LLDB-specific accessors and `Status`.

## Risks
Non-Apple POSIX builds reject fds >= `FD_SETSIZE`; Windows limits count rather than numeric value. The fd_sets are not rebuilt after `EINTR`, although `select` may mutate them, so repeated interrupted waits deserve scrutiny. Empty descriptor sets return an error.

## Test/Build Signals
Tests should cover no fds, timeout, read readiness, write readiness, error readiness where available, `EINTR` behavior, platform fd limit errors, and absolute timeout recomputation.
