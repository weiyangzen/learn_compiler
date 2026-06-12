# Research: sources/linux/include/uapi/linux/close_range.h

## Purpose
This header defines userspace flags for the `close_range` system call.

## Important APIs/Data Structures
The ABI consists of `CLOSE_RANGE_UNSHARE`, which unshares the file descriptor table before acting, and `CLOSE_RANGE_CLOEXEC`, which sets `FD_CLOEXEC` instead of closing descriptors.

## Control Flow
Userspace passes these flags to `close_range(first, last, flags)`. The kernel either closes the descriptor range, first unshares the descriptor table, or marks the range close-on-exec depending on the bitmask.

## Dependencies
The file has no include dependencies; it only provides constants.

## Integration Points
It integrates process setup, sandboxing, daemonization, language runtimes, and exec wrappers that need fast descriptor-range cleanup.

## Risks
Unsupported flag bits must be rejected by the syscall implementation. Incorrect use of `CLOSE_RANGE_CLOEXEC` can leave descriptors open until exec, while incorrect use of `CLOSE_RANGE_UNSHARE` can affect sharing semantics and resource usage.

## Test/Build Signals
Build signals are userspace compilation with the flags. Runtime signals include descriptor ranges closing or gaining `FD_CLOEXEC` as expected, and shared descriptor-table behavior changing only when `CLOSE_RANGE_UNSHARE` is requested.
