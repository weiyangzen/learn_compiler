# Research: sources/llvm-project/lldb/source/Plugins/Protocol/MCP/Resource.h

## Purpose
Declares `DebuggerResourceProvider`, which exposes LLDB debuggers and targets as MCP resources.

## Important APIs and Data Structures
Important APIs are `GetResources`, `ReadResource`, and private helpers `GetDebuggerResource`, `GetTargetResource`, `ReadDebuggerResource`, and `ReadTargetResource`. It returns MCP `Resource` descriptors and `ReadResourceResult` payloads.

## Control Flow
The provider enumerates resources first, then services URI reads by parsing `lldb://debugger/<id>` or `lldb://debugger/<id>/target/<idx>` forms and returning JSON text contents.

## Dependencies
Depends on MCP protocol/resource headers, LLDB forward declarations, LLDB ids, LLVM string refs and errors, and vector support.

## Integration Points
Integrates LLDB debugger and target state into MCP resource discovery and read operations used by `ProtocolServerMCP::Extend`.

## Risks
URI parsing must stay aligned with generated resource URIs. Returning target indices instead of stable target IDs means resources can shift as targets are added or removed.

## Test/Build Signals
Build signals include virtual override compatibility with `ResourceProvider`. Tests should enumerate debuggers/targets and read valid plus malformed URIs.
