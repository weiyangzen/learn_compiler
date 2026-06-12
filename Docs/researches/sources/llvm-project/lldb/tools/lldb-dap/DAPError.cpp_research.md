# Research: sources/llvm-project/lldb/tools/lldb-dap/DAPError.cpp

## Purpose
Implements lldb-dap-specific LLVM error types used to convert operational failures into DAP responses.

## Important APIs/data structures
Defines `DAPError::ID`, stores message/error-code/user-display metadata, implements `log` and `convertToErrorCode`, and defines `NotStoppedError` with the fixed message `not stopped`.

## Control flow
Handlers create `DAPError` or `NotStoppedError`; `BaseRequestHandler::BuildErrorResponse` later pattern-matches those types and maps them to protocol response bodies or DAP response messages.

## Dependencies
Depends on `DAPError.h`, `llvm::ErrorInfo`, `llvm::raw_ostream`, and standard error codes.

## Integration points
Used by request handlers, event helpers, attach/launch/restart paths, memory/evaluate logic, and generic response building.

## Risks
If error metadata is incomplete or the wrong type is used, clients may either hide important messages or show internal failures to users. `NotStoppedError` intentionally maps to a protocol-level not-stopped response.

## Test/build signals
Build confirms LLVM error RTTI IDs and interfaces. Tests should inspect failed DAP responses for user visibility, error body contents, and `notStopped` mapping.
