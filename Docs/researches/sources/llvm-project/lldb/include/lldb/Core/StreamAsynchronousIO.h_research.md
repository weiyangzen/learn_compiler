# Research: sources/llvm-project/lldb/include/lldb/Core/StreamAsynchronousIO.h

## Purpose
Adapts LLDB `Stream` writes to debugger asynchronous I/O channels, allowing text to be routed to stdout or stderr without blocking normal debugger streams.

## Important APIs/Data Structures
`StreamAsynchronousIO` derives from `Stream` and overrides `WriteImpl`. The `ForSTDOUT` enum selects stdout versus the alternate asynchronous channel. It stores a `Debugger &` and output selection.

## Control Flow
Callers write through the `Stream` interface. `WriteImpl` forwards the byte range to the debugger's asynchronous output mechanism and reports the number of bytes handled.

## Dependencies
Depends on `Stream`, `Debugger`, and standard byte-size types.

## Integration Points
Used by debugger subsystems that need stream formatting but want delivery through asynchronous debugger output instead of a raw file descriptor.

## Risks
Partial writes, debugger lifetime, and interleaving between stdout/stderr can affect user-visible output ordering.

## Test/Build Signals
Build checks should confirm `Stream` override compatibility. Tests should verify stdout/stderr routing, byte counts, and behavior during debugger teardown.
