# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_fd.h

## Purpose
Declares the TSan file-descriptor synchronization modeling interface used by interceptors.

## Important APIs/Data Structures
APIs cover fd lifecycle, acquire/release/access, pipe/event/signal/inotify/poll/socket creation, socket connect/accept, fork reset, fd location lookup, and path-to-address helpers.

## Control Flow
The header has no implementation flow; it defines entry points implemented in `tsan_fd.cpp`.

## Dependencies
Depends on `tsan_rtl.h` for `ThreadState`, `Tid`, `StackID`, and address types.

## Integration Points
POSIX interceptor code includes this header to notify the runtime about IO operations.

## Risks
The comments document intentionally coarse synchronization scopes, such as global local-file synchronization; callers must choose the right fd event API.

## Test/Build Signals
Build signal is successful linkage to `tsan_fd.cpp`; runtime signal is exercised by IO interceptor tests.
