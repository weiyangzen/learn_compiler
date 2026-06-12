# Research: sources/llvm-project/lldb/source/Host/posix/PipePosix.cpp

## Purpose
Implements POSIX pipes and FIFOs for LLDB's `Pipe` abstraction, including anonymous pipes, named pipes with unique names, reader/writer opening, descriptor release/close, and timeout-aware read/write.

## Important APIs/Data Structures
`PipePosix` stores read/write fds in `m_fds[READ]` and `m_fds[WRITE]`, guarded by read/write mutexes. Key methods are `CreateNew`, `CreateNew(name)`, `CreateWithUniqueName`, `OpenAsReader`, `OpenAsWriter`, descriptor access/release methods, `Close`, `Delete`, `CanRead`, `CanWrite`, `Read`, and `Write`.

## Control Flow
Anonymous creation prefers `pipe2(O_CLOEXEC)` where supported; otherwise it calls `pipe` and sets `FD_CLOEXEC`. Named creation uses `mkfifo`. `CreateWithUniqueName` builds a temp-path template and retries on `EEXIST`. `OpenAsWriter` loops until a reader exists or timeout expires, sleeping after `ENXIO` or `EINTR`. `Read` and `Write` use `SelectHelper` to wait for readiness before calling POSIX `read` or `write`.

## Dependencies
Depends on `PipeBase`, `FileSystem`, `HostInfo`, `SelectHelper`, LLVM filesystem/error helpers, and POSIX `pipe`, `pipe2`, `mkfifo`, `open`, `close`, `fcntl`, `read`, and `write`.

## Integration Points
Used by connection interrupt pipes, process launch error reporting, LLDB IPC helpers, main-loop interrupts, and child stdio plumbing.

## Risks
Named writer open uses polling sleep granularity of 100 ms, affecting timeout precision. Descriptor release transfers ownership and disables internal close, so callers must close released fds. `O_CLOEXEC` availability is platform-dependent. Read/write only perform one syscall after readiness and can return short transfers.

## Test/Build Signals
Tests should cover anonymous pipe IO, FIFO reader/writer rendezvous, unique-name retry behavior, timeout on writer open, descriptor release, and close idempotence. Build signals include `pipe2` platform guards and `O_CLOEXEC` availability.
