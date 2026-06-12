# Research: sources/llvm-project/lldb/source/Protocol/MCP/Transport.cpp

## Purpose
This file implements the MCP `Transport` wrapper around LLDB's JSON-RPC transport. It adds an optional logging callback.

## Important APIs and Data Structures
`Transport::Transport` takes a `MainLoop`, input and output `IOObjectSP`s, and a `LogCallback`. It initializes `JSONRPCTransport` with the loop and IO objects, then stores the callback. `Transport::Log` invokes the callback if one exists.

## Control Flow
Construction wires the underlying JSON-RPC transport. Logging is a single conditional callback invocation.

## Dependencies
The implementation depends on `lldb/Protocol/MCP/Transport.h`, LLVM `StringRef`, LLDB `MainLoop`, and LLDB IO object types through the header.

## Integration Points
`Server::Accept` receives `MCPTransportUP` instances and registers binders as message handlers. The log callback allows embedding code to route transport messages into LLDB or host logging.

## Risks
The class does not own logging behavior beyond the callback; dropped or null callbacks silently suppress logs. Correct operation depends on the base `JSONRPCTransport` handling the actual IO and event-loop lifecycle.

## Test/Build Signals
Tests should verify the constructor works with valid IO objects, `Log` calls the callback exactly when provided, and server/binder registration can use this transport as an `MCPTransport`.
