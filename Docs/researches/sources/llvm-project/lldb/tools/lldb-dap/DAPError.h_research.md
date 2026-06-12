# Research: sources/llvm-project/lldb/tools/lldb-dap/DAPError.h

## Purpose
Declares custom error classes for lldb-dap request handling.

## Important APIs/data structures
`DAPError` derives from `llvm::ErrorInfo<DAPError>` and carries a message, `std::error_code`, `show_user`, optional URL, and URL label. `NotStoppedError` derives from `llvm::ErrorInfo<NotStoppedError>` and represents requests that require a stopped process.

## Control flow
Handlers return these errors through `llvm::Error` or `llvm::Expected`. The request framework consumes them and emits DAP-compatible error responses.

## Dependencies
Uses LLVM error support and standard optional/string/error-code types.

## Integration points
Integrated with `RequestHandler.cpp` error response construction and used across request handlers that validate process state, target state, user arguments, or LLDB operation failures.

## Risks
The distinction between user-facing and hidden errors matters for UX. `DAPError` defaults to `show_user = true`, so callers must opt out for noisy internal errors.

## Test/build signals
Compile-time signal is correct `ErrorInfo` use. Protocol tests should verify `ErrorResponseBody` fields and cancellation/not-stopped behavior.
