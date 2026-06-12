# Research: sources/llvm-project/lldb/source/Host/windows/PipeWindows.cpp

## Purpose
Implements Windows pipes for LLDB using named pipes with overlapped IO, even when callers request anonymous pipe semantics.

## Important APIs/Data Structures
`PipeWindows` stores native read/write `HANDLE`s, CRT fds, and separate read/write `OVERLAPPED` structures. Key methods are `CreateNew`, `CreateNew(name)`, `CreateWithUniqueName`, `OpenAsReader`, `OpenAsWriter`, `OpenNamedPipe`, descriptor access/release/close methods, `CanRead`, `CanWrite`, `GetReadNativeHandle`, `GetWriteNativeHandle`, `Read`, and `Write`.

## Control Flow
`CreateNew` synthesizes a unique pipe name from process id, static serial, and serial counter. Named creation creates an inbound named pipe for the read end and opens the write end with `CreateFileA`. Unique-name creation uses RPC UUIDs. Reads and writes start overlapped IO, wait for the event with optional timeout, cancel on timeout, tolerate `ERROR_NOT_FOUND` races after cancellation, and finish with `GetOverlappedResult`.

## Dependencies
Depends on Windows named pipe APIs, CRT `_open_osfhandle` and `_close`, RPC UUID APIs, LLVM formatting/process helpers, and LLDB `Status`/`Timeout`.

## Integration Points
Used by Windows process launch, pseudoconsole fallback pipe mode, main-loop pipe monitoring, and LLDB host IPC.

## Risks
Closing either pipe end can close underlying named-pipe resources; the code comments call this out. Descriptor release closes overlapped events and transfers CRT fd ownership. `OpenAsWriter` ignores timeout and returns the immediate open result. Timeout cancellation has a race that is explicitly handled for one error case.

## Test/Build Signals
Tests should cover named pipe creation, unique names, read/write with timeout, release/close behavior, invalid handles, and overlapped cancellation races. Build signals include named pipe, RPC, and CRT fd APIs.
