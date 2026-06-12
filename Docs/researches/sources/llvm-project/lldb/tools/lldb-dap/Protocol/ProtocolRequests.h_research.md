# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/ProtocolRequests.h

## Purpose
This header declares lldb-dap's typed request argument and response body structures for the DAP requests supported by the adapter.

## Important APIs/Data Structures
- Session/configuration types: `InitializeRequestArguments`, `Configuration`, `LaunchRequestArguments`, `AttachRequestArguments`, and `DAPSession`.
- Execution types: `ContinueArguments`, `NextArguments`, `StepInArguments`, `StepOutArguments`, `PauseArguments`, and `StackTraceArguments`.
- Breakpoint types: source, function, instruction, data, exception, and breakpoint-location arguments/responses.
- Data inspection/mutation types: scopes, variables, setVariable, evaluate, read/write memory, disassemble, locations.
- Module/source types: source, modules, module symbols, compile units.
- `ClientFeature`, `PathFormat`, `Console`, `EvaluateContext`, and filter enums define protocol choices.

## Control Flow
The header does not execute logic, but it defines the typed pipeline: parse raw request JSON into one argument struct, run the corresponding handler, then serialize the response body declared next to the request. Defaults encode DAP assumptions such as invalid IDs, statement stepping, no child references, and optional pagination.

## Dependencies
It depends on protocol base/types, LLDB invalid constants and typedefs, LLVM dense sets/string maps/JSON, and C++ chrono, optional, variant, vector, and string.

## Integration Points
Every request handler in the listed subset consumes argument types and returns response types from this header. Protocol dispatch, capability negotiation, launch/attach setup, breakpoint management, and variable/memory operations all share this contract.

## Risks
The file is large and central, so changes can affect many handlers and JSON serializers. Defaults must match both DAP and LLDB semantics; for example invalid frame/thread/source sentinels must be interpreted consistently. Some lldb-dap extension fields live beside standard DAP fields and need stable names for client compatibility.

## Test/Build Signals
Build coverage requires all handler declarations and protocol serializers to agree with these structs. Tests should use JSON round trips and handler-level requests for every request family, especially optional/default fields and extension fields.
