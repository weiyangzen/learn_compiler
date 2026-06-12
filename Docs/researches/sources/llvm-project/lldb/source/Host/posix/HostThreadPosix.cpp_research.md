# Research: sources/llvm-project/lldb/source/Host/posix/HostThreadPosix.cpp

## Purpose
Implements POSIX thread operations behind LLDB's `HostThread` abstraction: joining, cancellation, detaching, and ownership reset.

## Important APIs/Data Structures
`HostThreadPosix` derives from `HostNativeThreadBase` and exposes constructors, destructor, `Join`, `Cancel`, and `Detach`. The underlying thread token is `pthread_t` through `lldb::thread_t`.

## Control Flow
`Join` calls `pthread_join` for joinable threads, returns `EINVAL` for non-joinable threads, stores a null result when needed, and resets the native thread state. `Detach` similarly calls `pthread_detach` when joinable and resets state. `Cancel` is intentionally unreachable on most POSIX hosts; FreeBSD uses `pthread_cancel`.

## Dependencies
Uses `Status`, LLDB thread typedefs, and POSIX `pthread_join`, `pthread_detach`, and conditionally `pthread_cancel`.

## Integration Points
Used by `ThreadLauncher`, child-process monitoring, main-loop helpers, and any host-side worker thread abstraction on POSIX LLDB builds.

## Risks
Cancellation is not generally supported and will trip `llvm_unreachable` outside FreeBSD, so callers must not rely on cancellation for normal shutdown. `Join` and `Detach` reset the wrapper regardless of success state, so reuse after failure requires care.

## Test/Build Signals
Tests should cover launching a thread, joining with result propagation, detaching, invalid joins, and FreeBSD-only cancel behavior if enabled. Build sensitivity is limited to pthread availability and platform guards.
