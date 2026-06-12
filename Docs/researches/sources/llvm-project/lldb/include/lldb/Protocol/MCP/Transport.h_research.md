# Research: sources/llvm-project/lldb/include/lldb/Protocol/MCP/Transport.h

## Purpose
Adapts LLDB host JSON transport templates to the MCP message and error model.

## Important APIs/Data Structures
`ProtocolDescriptor` defines request/response/event aliases, request/notification/response factories, keys for matching responses and dispatching methods, and extraction logic that maps MCP error responses to `MCPError`. Type aliases define `MCPTransport`, `MCPBinder`, and `MCPBinderUP`. `LogCallback` is a transport-independent logger. `Transport` derives from `JSONRPCTransport<ProtocolDescriptor>`, owns a log callback, deletes copying, and overrides `Log`.

## Control Flow
The JSON transport uses the descriptor to create outgoing messages, key incoming responses/requests, extract params/results, and convert `llvm::Error` into MCP response errors. Concrete `Transport` wires the descriptor to main-loop IO objects.

## Dependencies
Depends on LLDB `JSONTransport`, MCP error/protocol headers, LLDB forward declarations, LLVM unique functions/string refs/errors, and system types.

## Integration Points
Integrated by `Server::Accept` and any MCP client/server path that needs JSON-RPC over LLDB IO objects.

## Risks
The descriptor currently uses `int64_t` response keys and assumes response ids are numeric. Since MCP `Id` also permits strings, string response ids could break matching if not constrained elsewhere. Error conversion must preserve protocol codes and messages.

## Test/Build Signals
Build signals include JSON conversion declarations matching implementation files and successful compilation of lldb-mcp clients/servers. Runtime signals are initialize, tools/list, tools/call, resources/list, resources/read, JSON-RPC error responses, and transport logging.
