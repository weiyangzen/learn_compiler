# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/ProtocolTypes.h

## Purpose

`ProtocolTypes.h` declares the lldb-dap C++ model for Debug Adapter Protocol data objects that are shared across requests, responses, events, and utility code. It is intentionally partial: it adds DAP structs, enums, and JSON conversion declarations as lldb-dap needs them, while using LLDB-specific extension fields where the adapter needs extra state.

## Important APIs and Data Structures

- Sentinel macros `LLDB_DAP_INVALID_SRC_REF`, `LLDB_DAP_INVALID_VALUE_LOC`, and `LLDB_DAP_INVALID_STACK_FRAME_ID` define invalid protocol IDs.
- Capability-related types include `ExceptionBreakpointsFilter`, `ColumnDescriptor`, `BreakpointMode`, `AdapterFeature`, and `Capabilities`.
- Source and execution types include `Source`, `Scope`, `StepInTarget`, `Thread`, `StackFrameFormat`, and `StackFrame`.
- Breakpoint types include `BreakpointLocation`, `BreakpointReason`, `Breakpoint`, `SourceBreakpoint`, `FunctionBreakpoint`, `DataBreakpoint`, and `InstructionBreakpoint`.
- Disassembly, module, variable, and exception surfaces include `DisassembledInstruction`, `Module`, `VariablePresentationHint`, `Variable`, `ExceptionBreakMode`, `ExceptionDetails`, and `CompileUnit`.
- Every protocol type either declares `fromJSON`, `toJSON`, or both, tying this header to the adapter's protocol serialization layer.

## Control Flow

This header has no runtime control flow. Its declarations shape the flow elsewhere: JSON request parsing fills these structs, adapter logic mutates or queries them, and response/event serialization emits them through `toJSON`. Optional fields mirror DAP's optional properties, while default member values encode lldb-dap's fallback behavior for absent JSON fields.

## Dependencies

The file depends on `Protocol/DAPTypes.h` for lldb-dap aliases and reference types, `Protocol/ProtocolBase.h` for base protocol messages, LLDB defines/types for invalid constants and address/thread IDs, `llvm::DenseSet` for feature sets, and `llvm::json` for conversion signatures. It also uses standard `cstdint` and `optional`.

## Integration Points

These declarations are consumed by request handlers, breakpoint classes, variable storage, protocol utilities, and the transport layer. `ProtocolUtils.cpp` constructs `Module`, `Source`, `Thread`, and `ExceptionBreakpointsFilter`; `SourceBreakpoint` and `Watchpoint` consume breakpoint request types and return `Breakpoint`; `Variables.cpp` produces `Scope` and `Variable` objects.

## Risks

Because this file mirrors an evolving external protocol, field names and defaults must stay aligned with DAP clients. The `AdapterFeature` enum uses first/last sentinels, so inserting features outside the intended range can break iteration code. Several integer defaults use LLDB invalid values; code that treats them as valid line, column, address, frame, or reference values can leak bogus protocol state. LLDB extension fields such as module debug info size and source adapter data require clients to preserve unknown fields correctly.

## Test and Build Signals

Build signals include successful compilation of all `fromJSON` and `toJSON` definitions against this header. Test signals include DAP initialize capability payloads, breakpoint round trips, stack frame/source rendering, variables responses, modules responses, disassembly responses, and JSON parser diagnostics for malformed protocol objects.
