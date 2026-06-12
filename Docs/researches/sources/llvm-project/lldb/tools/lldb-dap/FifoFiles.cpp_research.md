# Research: sources/llvm-project/lldb/tools/lldb-dap/FifoFiles.cpp

## Purpose
Implements filesystem FIFO or Windows named-pipe communication used for run-in-terminal coordination.

## Important APIs/data structures
`FifoFile` wraps path and pipe handle. `CreateFifoFile` creates a named pipe on Windows or `mkfifo` on POSIX. `FifoFileIO` reads/writes one-line JSON values with timeouts.

## Control flow
Construction opens/connects platform pipe handles as needed. Destruction closes Windows handles or unlinks POSIX FIFOs. `ReadJSON` and `SendJSON` run blocking I/O in async tasks and return timeout errors if not completed in time.

## Dependencies
Depends on LLDB host pipe types, Windows pipe APIs or POSIX `mkfifo/unlink`, JSON utilities, LLVM errors/JSON, and standard streams/futures.

## Integration points
Used by run-in-terminal launch flow to exchange launcher PID/error/attach status between adapter and helper endpoint.

## Risks
Timeout handling intentionally leaks futures to avoid blocking on stuck I/O. POSIX read/write opens the FIFO path per operation, so endpoint ordering matters.

## Test/build signals
Tests should cover JSON round-trips, invalid JSON, timeout paths, cleanup/unlink, and Windows/POSIX platform branches.
