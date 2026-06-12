# Research: sources/llvm-project/lldb/source/Protocol/MCP/Protocol.cpp

## Purpose
This file implements JSON serialization, deserialization, and equality helpers for MCP protocol data structures. It maps LLDB's MCP model onto JSON-RPC 2.0 messages and MCP initialize/tools/resources payloads.

## Important APIs and Data Structures
Major functions are `toJSON` and `fromJSON` overloads for `Request`, `Response`, `Notification`, `Message`, `Error`, `Resource`, `TextResourceContents`, `ReadResourceResult`, `TextContent`, `ToolDefinition`, `Implementation`, capabilities, initialize params/result, tool call/list params/results, and resource params/results. `Id` is serialized as either integer or string. `mapRaw` preserves arbitrary JSON values for params, data, schemas, arguments, and structured content.

## Control Flow
Parsing of `Message` first validates `jsonrpc == "2.0"`, then classifies by fields: no `id` means notification, `id` plus `method` means request, and `id` plus `result` or `error` means response. Response parsing enforces mutual exclusion between `result` and `error`.

## Dependencies
The file depends on `lldb/Protocol/MCP/Protocol.h`, LLVM JSON support, and LLVM error handling for unreachable cases.

## Integration Points
`Server.cpp` and `Transport`/binder code rely on these mappings for wire-format correctness. Tool and resource providers use the protocol structs serialized here.

## Risks
`fromJSON(ServerCapabilities)` currently only detects `tools`, while serialization supports resources, completions, and logging; client-side capability parsing may be incomplete if expanded. Raw JSON values are moved/copied from source values, so callers must preserve schema/data shape themselves. Message classification depends on JSON-RPC field conventions and rejects malformed or ambiguous responses.

## Test/Build Signals
Tests should round-trip every protocol structure, validate rejection of unsupported JSON-RPC versions, reject responses containing both `result` and `error`, accept string and numeric IDs, and verify optional fields are omitted or parsed as expected.
