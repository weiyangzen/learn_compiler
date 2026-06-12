# Research: sources/llvm-project/lldb/unittests/DAP/ProtocolTypesTest.cpp

## Purpose
This large test file validates JSON conversion for many reusable DAP protocol types, LLDB DAP extensions, enums, and event/request payload fragments. It acts as the main schema contract test for protocol objects shared across handlers.

## Important APIs/data structures
The file covers types including `ExceptionBreakpointsFilter`, `Source`, `ColumnDescriptor`, `BreakpointMode`, `Breakpoint`, `SourceBreakpoint`, `FunctionBreakpoint`, `DataBreakpoint`, `Capabilities`, `Scope`, `DisassembledInstruction`, `Thread`, `ThreadsResponseBody`, `CapabilitiesEventBody`, `ExceptionFilterOptions`, `SetExceptionBreakpointsArguments`, `StepInTarget`, `ReadMemoryArguments`, `ReadMemoryResponseBody`, `Module`, `ModulesArguments`, `ModulesResponseBody`, `VariablePresentationHint`, `Variable`, `VariablesArguments`, `VariablesResponseBody`, `CompletionItem`, `CompletionsArguments`, `CompletionsResponseBody`, `InvalidatedEventBody`, `MemoryEventBody`, `DataBreakpointInfoArguments`, `ExceptionDetails`, `StackFrameFormat`, `StackFrame`, and `DAPSession`.

## Control flow
Most tests populate protocol structs, round-trip them through JSON, or compare `PrettyPrint` output to explicit expected JSON. Enum tests iterate through value/string mappings and verify invalid values are rejected. Parsing tests check required-key diagnostics for structures such as `Thread`, `VariablesArguments`, `CompletionsArguments`, and exception breakpoint options.

## Dependencies
The test depends on `Protocol/ProtocolTypes.h`, `Protocol/ProtocolEvents.h`, `Protocol/ProtocolRequests.h`, DAP extension types, LLVM JSON support, LLVM expected/error testing helpers, gtest, gmock, and LLDB public enumerations.

## Integration points
These protocol types are reused by request handlers, event emitters, variable storage, module reporting, memory access, completion, disassembly, stack trace, exception breakpoint, and capability negotiation code. The test keeps client-facing JSON stable across those paths.

## Risks
Because this is a schema test, expected JSON formatting and exact error messages can be brittle. The file covers many representative fields but not every combination of optional fields or numeric boundary. Some tests validate serialization only and do not parse the same type back.

## Test/build signals
Passing tests signal stable DAP wire schemas, enum string mappings, memory-reference formatting, base64 memory encoding, and required-field validation. Failures identify protocol compatibility changes that need coordinated handler and client updates.
