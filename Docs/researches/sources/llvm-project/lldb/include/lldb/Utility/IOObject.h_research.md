# Research: sources/llvm-project/lldb/include/lldb/Utility/IOObject.h

## Purpose
`IOObject` is LLDB's abstract interface for readable, writable, closeable I/O endpoints. It gives higher-level code a common shape for files, sockets, pipes, and other waitable handles.

## Important APIs/Data Structures
`lldb_private::IOObject` defines `FDType` values for read, write, and exception-style descriptor categories. It aliases `WaitableHandle` to `lldb::file_t` and provides `kInvalidHandleValue`. The abstract methods are `Read`, `Write`, `IsValid`, `Close`, and `GetWaitableHandle`; concrete subclasses supply endpoint-specific behavior.

## Control Flow
Clients hold an `IOObject` pointer or smart pointer, call `Read`/`Write` with a mutable byte count, test validity, close the endpoint, or obtain a waitable handle for event loops. The byte count is both input capacity/request and output completion count.

## Dependencies
The header includes LLDB private/type definitions plus C stdarg, stdio, and sys/types declarations. It returns `Status` by value, relying on LLDB's error utility.

## Integration Points
`IOObject` is a base for LLDB communication and connection abstractions that need uniform I/O and wait integration. It pairs naturally with polling/select helpers and platform file/socket wrappers.

## Risks
Implementations must update `num_bytes` correctly on partial I/O and preserve platform-specific error details in `Status`. `GetWaitableHandle` may not be meaningful for every endpoint, so callers must respect `kInvalidHandleValue`.

## Test/Build Signals
Concrete subclass tests should verify partial reads/writes, invalid handles, close idempotence, and waitable handle behavior. Header build failures affect transport and communication layers.
