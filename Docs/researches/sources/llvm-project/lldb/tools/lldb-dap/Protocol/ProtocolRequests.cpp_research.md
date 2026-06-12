# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/ProtocolRequests.cpp

## Purpose
This file implements JSON parsing for DAP request argument types and serialization for request response bodies used by lldb-dap.

## Important APIs/Data Structures
- Parsing helpers: `parseEnv`, `parseTimeout`, and `parseSourceMap`.
- Enum parsers for `PathFormat`, `Console`, variables filters, and evaluate context.
- Request argument parsers for initialize, launch, attach, stepping, breakpoints, memory, variables, evaluate, stack trace, restart, and others.
- Response serializers for continue, completions, scopes, source, threads, breakpoints, memory, modules, variables, evaluate, locations, compile units, and stack trace.

## Control Flow
Most functions use `llvm::json::ObjectMapper` to map required and optional fields. Launch and attach parsing add semantic validation after field mapping, such as requiring a program or launch commands and rejecting mutually exclusive attach modes. Memory/disassemble requests decode memory references through `JSONUtils`. Restart parsing tries launch arguments first, then attach arguments, and reports an error if neither shape parses.

## Dependencies
The file depends on `ProtocolRequests.h`, `JSONUtils.h`, `ProtocolBase.h`, `ProtocolTypes.h`, LLDB invalid constants, LLVM `StringMap`, `DenseMap`, `StringSwitch`, JSON, and Base64 support.

## Integration Points
Request dispatch uses these parsers to convert raw `Request.arguments` into handler-specific argument structs. Handlers return response body structs serialized here. Client capability negotiation from initialize feeds adapter feature behavior.

## Risks
Some fields are mapped with `map` even though the C++ struct uses optionals, meaning the parser accepts missing values through ObjectMapper semantics but can be confusing to maintain. Restart argument detection depends on successfully parsing one of two large request shapes, so validation errors from the first attempt are intentionally discarded. Launch and attach validation must stay aligned with package configuration documentation.

## Test/Build Signals
Tests should cover environment object and array formats, source map object and pair-array formats, timeout numeric parsing, launch/attach validation failures, memory-reference parsing, optional response field omission, restart launch/attach detection, and stack-trace format parsing. Build coverage links most protocol types.
