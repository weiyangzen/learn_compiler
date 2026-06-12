# Research: sources/llvm-project/lldb/source/Host/common/ThreadLauncher.cpp

## Purpose
Centralizes host thread creation for LLDB and returns a `HostThread` wrapper while transferring trampoline ownership only after successful creation.

## Important APIs/Data Structures
- `ThreadLauncher::LaunchThread(name, impl, min_stack_byte_size)` returns `llvm::Expected<HostThread>`.
- `HostThreadCreateInfo` packages the name and callable.
- `HostNativeThread::ThreadCreateTrampoline` is the platform entry point.

## Control Flow
The function allocates create info, creates a Windows `_beginthreadex` thread or POSIX `pthread_create` thread, optionally configures POSIX stack size, and maps errors to LLVM errors. Under address sanitizer it increases small stack requests by 8 MiB. On success it releases the unique pointer because the trampoline owns the create info, then returns `HostThread`.

## Dependencies
Depends on LLDB host thread abstractions, pthreads or Windows threading APIs, and LLVM Windows/generic error conversion.

## Integration Points
Used by host services needing background execution, including macOS terminal launch handshakes and child monitoring support. It abstracts platform thread handles for later join/detach through `HostThread`.

## Risks
If stack-size attribute setup fails, the thread may be created with default attributes rather than returning an error. Ownership is subtle: releasing `info_up` before a successful thread start would leak, so the release-after-success ordering is important.

## Test/Build Signals
Tests should cover successful launch/join, callable result propagation through the trampoline, invalid stack sizes, and Windows/POSIX error mapping. ASAN builds should verify larger stack behavior does not regress thread creation.
