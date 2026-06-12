# Research: sources/llvm-project/lldb/tools/lldb-dap/JSONUtils.h

## Purpose
This header declares lldb-dap JSON helper APIs and variable-description utilities shared across request handlers, protocol serialization, and event construction.

## Important APIs/Data Structures
- `EmplaceSafeString`, `GetInteger`, `EncodeMemoryReference`, and `DecodeMemoryReference` provide low-level JSON/memory utilities.
- `VariableDescription` is the central struct for representing `SBValue` UI metadata.
- `ValuePointsToCode`, `PackLocation`, and `UnpackLocation` support declaration/value location references.
- `CreateRunInTerminalReverseRequest` defines the reverse-request payload contract.
- `CreateTerminatedEventObject`, `CreateInitializedEventObject`, and `JSONToString` support event and transport serialization.

## Control Flow
The header defines no runtime logic beyond the `GetInteger` template. Its declarations organize flows where request handlers create protocol bodies, convert LLDB values to DAP fields, and create JSON messages/events for the adapter transport.

## Dependencies
It depends on `DAPForward.h`, protocol request definitions, LLDB `SBType` and `SBValue`, LLVM `StringMap`, `StringRef`, and JSON types, plus C++ optional/vector/string utilities.

## Integration Points
Handlers for variables, evaluate, memory, launch, termination, initialization, and generic response construction use this header. Protocol request/type implementation files depend on its memory-reference functions.

## Risks
Because `VariableDescription` stores `llvm::StringRef` fields derived from an `SBValue`, lifetime assumptions matter and should remain tied to LLDB's API semantics. The header is broad, so adding dependencies here can increase rebuild cost and coupling across lldb-dap.

## Test/Build Signals
Header inclusion should remain clean for both handlers and protocol sources. Behavioral tests belong to `JSONUtils.cpp` users: memory references, variable display, location packing, and event JSON generation.
