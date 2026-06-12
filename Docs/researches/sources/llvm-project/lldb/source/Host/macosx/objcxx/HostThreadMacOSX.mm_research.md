# Research: sources/llvm-project/lldb/source/Host/macosx/objcxx/HostThreadMacOSX.mm

## Purpose
Provides the macOS-specific thread creation trampoline that wraps POSIX thread startup in an Objective-C autorelease pool.

## Important APIs/Data Structures
- `HostThreadMacOSX::ThreadCreateTrampoline(lldb::thread_arg_t)` returns `lldb::thread_result_t`.
- Delegates to `HostThreadPosix::ThreadCreateTrampoline`.

## Control Flow
The trampoline enters an `@autoreleasepool`, calls the POSIX trampoline with the original argument, and returns its result. This ensures Objective-C temporaries created on LLDB worker threads are drained.

## Dependencies
Depends on `HostThreadMacOSX.h`, CoreFoundation, Foundation, and the POSIX host-thread implementation.

## Integration Points
Used as the native thread entry point on macOS builds through the host thread abstraction.

## Risks
Any code running before the autorelease pool would not be covered, but this wrapper is intentionally minimal. It relies on Objective-C++ compilation.

## Test/Build Signals
Build must compile as Objective-C++. Runtime thread tests should verify normal thread callbacks still execute and Objective-C autoreleased objects can be created safely on host threads.
