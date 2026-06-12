# Research: sources/llvm-project/lldb/include/lldb/Host/windows/PipeWindows.h

## Purpose
Declares the Windows implementation of LLDB's pipe abstraction.

## Important APIs and Data Structures
`PipeWindows` derives from `PipeBase`, stores read/write pipe handles, and implements anonymous/named pipe creation, unique-name creation, reader/writer open, capability checks, fd getters, fd release, descriptor close, and validity.

## Control Flow
Clients create or open pipes, pass handles/fds to process launch or connection code, and release ownership when handles are transferred.

## Dependencies
Depends on `PipeBase` and Windows pipe/handle APIs in the implementation.

## Integration Points
Used for Windows process stdio redirection, host IPC, and connection interruption paths.

## Risks
Handle-to-fd conversion, inheritable flags, named-pipe connection timing, and ownership transfer are the main risks.

## Test/Build Signals
Signals include Windows pipe tests, process launch redirection tests, and Windows host builds.
