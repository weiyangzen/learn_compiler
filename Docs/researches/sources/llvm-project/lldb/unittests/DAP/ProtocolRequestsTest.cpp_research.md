# Research: sources/llvm-project/lldb/unittests/DAP/ProtocolRequestsTest.cpp

## Purpose
This file tests JSON parsing and serialization for DAP request argument and response-body types. It focuses on required-field enforcement, optional-field emission, variant restart arguments, and expected wire shapes for request-specific payloads.

## Important APIs/data structures
Covered types include `ExceptionInfoArguments`, `ExceptionInfoResponseBody`, `EvaluateArguments`, `EvaluateResponseBody`, `InitializeRequestArguments`, `PauseArguments`, `LocationsArguments`, `LocationsResponseBody`, `CompileUnitsArguments`, `CompileUnitsResponseBody`, `TestGetTargetBreakpointsResponseBody`, `RestartArguments`, `LaunchRequestArguments`, `AttachRequestArguments`, `StackTraceArguments`, `StackTraceResponseBody`, `SetVariableArguments`, and `CancelArguments`.

## Control flow
Each test either parses JSON into a protocol argument object or builds a response body and compares its pretty-printed JSON with an expected value. Negative tests parse missing or malformed required fields and assert specific `json::Path` error messages. `RestartArguments` selects between monostate, launch, and attach alternatives based on nested keys.

## Dependencies
The file depends on `Protocol/ProtocolRequests.h`, `Protocol/ProtocolTypes.h`, LLDB DAP protocol enums, LLVM JSON parsing, LLVM expected/error matchers, pretty-print test utilities, gtest, and `std::optional`.

## Integration points
These request/response types are the schema boundary between client JSON and LLDB DAP request handlers. They feed handlers for exception info, evaluation, initialization, pause, source locations, compile units, restart, stack trace, variable mutation, and cancellation.

## Risks
The tests are broad but not exhaustive. They validate selected optional fields and error messages, but many combinations, unknown keys, boundary integer sizes, and complete request wrappers are outside this file. Error-text assertions can be brittle if parser diagnostics are intentionally reworded.

## Test/build signals
Passing tests indicate stable DAP request schemas and parser strictness. Failures usually point to protocol field renames, changed default values, variant-selection changes, or JSON diagnostic drift.
