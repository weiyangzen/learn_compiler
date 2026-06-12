# Research: sources/llvm-project/lldb/source/Host/windows/ConnectionConPTYWindows.cpp

## Purpose
Implements `ConnectionConPTY`, a Windows connection wrapper that reads LLDB process output from a `PseudoConsole` while reusing `ConnectionGenericFile` for overlapped stdout-handle reads.

## Important APIs/Data Structures
The class stores a shared `PseudoConsole` and inherits generic file connection behavior. Key methods are the constructor, `Connect`, `Disconnect`, `Read`, and intentionally unimplemented `Write`.

## Control Flow
Construction initializes the base `ConnectionGenericFile` with the pseudoconsole stdout handle without ownership. `Connect` succeeds only when the pseudoconsole is connected. `Disconnect` closes the pseudoconsole. `Read` waits on the pseudoconsole mutex/condition variable while it is stopping, returns EOF if disconnected, otherwise delegates to `ConnectionGenericFile::Read` and strips ConPTY escape sequences on received data.

## Dependencies
Depends on `ConnectionGenericFileWindows`, `PseudoConsole`, `Status`, `Timeout`, and `StripConPTYSequences` from the ConPTY support header.

## Integration Points
Used when LLDB launches or attaches to an inferior through Windows ConPTY mode and needs a `Connection`-style read endpoint for terminal output.

## Risks
`Write` is `llvm_unreachable`, so callers must send input through the pseudoconsole input path rather than this connection. Read behavior depends on `PseudoConsole` connection state and condition-variable signaling during close. Escape stripping has first-read state through `m_conpty_sequences_stripped`.

## Test/Build Signals
Tests should cover connected/disconnected reads, close during blocking read, ConPTY initialization sequences, and ensuring no write path calls this class. Build requires Windows ConPTY-related headers and the host Windows connection implementation.
