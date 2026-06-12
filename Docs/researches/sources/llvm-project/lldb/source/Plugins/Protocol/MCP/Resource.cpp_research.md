# Research: sources/llvm-project/lldb/source/Plugins/Protocol/MCP/Resource.cpp

## Purpose
Implements MCP resource enumeration and JSON reads for debugger and target state.

## Important APIs and Data Structures
Defines internal `DebuggerResource` and `TargetResource` structs with `toJSON` helpers. Implements resource descriptor creation, `GetResources`, URI validation in `ReadResource`, and JSON result construction in `ReadDebuggerResource` and `ReadTargetResource`.

## Control Flow
Enumeration loops over `Debugger::GetNumDebuggers`, emits one debugger resource per debugger, and one target resource per target. Reading splits the URI scheme and path, validates `lldb` protocol and `debugger` prefix, parses debugger and optional target indices, then looks up LLDB objects and serializes selected fields into `TextResourceContents` with `application/json` MIME type.

## Dependencies
Depends on `Debugger`, `Module`, MCP error types, LLVM error extras, and JSON formatting.

## Integration Points
Connects live debugger/target state to MCP clients through resource listing and reading. Target resources expose architecture, executable path, platform, dummy/selected flags, and index metadata.

## Risks
The code checks `components.size() > 3` before reading `components[3]`; a URI with exactly three components ending in `target` falls through to debugger read instead of an unsupported target URI. Resource text uses `formatv` on JSON values, so consumers rely on LLVM JSON formatting. Target indices are not stable identifiers.

## Test/Build Signals
Tests should cover resource enumeration with multiple debuggers and targets, debugger JSON fields, target JSON fields, unsupported protocols, invalid IDs, missing debuggers/targets, and boundary URI component counts.
