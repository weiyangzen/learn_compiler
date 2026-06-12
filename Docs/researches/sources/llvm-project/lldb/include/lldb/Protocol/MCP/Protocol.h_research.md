# Research: sources/llvm-project/lldb/include/lldb/Protocol/MCP/Protocol.h

## Purpose
Defines LLDB MCP protocol data structures based on the 2024-11-05 Model Context Protocol schema and JSON-RPC message shapes.

## Important APIs/Data Structures
Key data structures include `Id`, `Request`, `Response`, `Notification`, `Message`, `Error`, resource structs, text content, tool definitions, `ToolArguments`, implementation metadata, client/server capabilities, initialize params/results, list/read resources results, list/call tool params/results, `Void`, and `MakeRequest`. Every public struct declares `toJSON`/`fromJSON`, and core message types also declare equality operators.

## Control Flow
Incoming JSON is parsed into `Message` variants, dispatched by method, and serialized back through `toJSON`. Initialization negotiates protocol version/capabilities. Resource and tool requests use params/result structs to preserve typed handler boundaries while still carrying arbitrary JSON where the schema allows it.

## Dependencies
Depends on LLVM `StringRef` and JSON support plus standard optional, string, variant, and vector.

## Integration Points
Used by `Server`, `Transport`, `Tool`, and `Resource` declarations as the common wire contract. It is the typed bridge between LLDB services and MCP clients.

## Risks
Schema drift is the main risk: field names, optionality, and protocol version must stay aligned with MCP expectations. `Id` intentionally differs from JSON-RPC null handling, so conversion code must reject null ids. Arbitrary JSON fields need careful validation in handlers.

## Test/Build Signals
Build signals include JSON conversion declarations matching implementation files and successful compilation of lldb-mcp clients/servers. Runtime signals are initialize, tools/list, tools/call, resources/list, resources/read, JSON-RPC error responses, and transport logging.
