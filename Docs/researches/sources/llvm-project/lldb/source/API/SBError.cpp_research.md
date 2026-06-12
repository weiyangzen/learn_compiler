# Research: sources/llvm-project/lldb/source/API/SBError.cpp

## Purpose
`SBError.cpp` implements the public error/status wrapper used throughout the SB API. It exposes error strings, codes, error type, structured error data, and mutation helpers.

## Important APIs/Data Structures
The class lazily owns a `Status` via `m_opaque_up`. APIs include construction from strings or moved `Status`, `GetCString`, `Clear`, `Fail`, `Success`, `GetError`, `GetType`, `GetErrorData`, `SetError`, `SetErrorToErrno`, `SetErrorToGenericError`, string/format setters, `CreateIfNeeded`, private accessors, and `GetDescription`.

## Control Flow
Most mutators call `CreateIfNeeded` before writing private status. Query APIs handle null status as success/no error. Structured error data is wrapped in `SBStructuredData` if present. Description prints the current status message or "No value".

## Dependencies
Dependencies include `Status`, `SBStructuredData`, `StructuredDataImpl`, `SBStream`, `llvm::format` style varargs support, and instrumentation.

## Integration Points
Nearly every SB API uses `SBError` for recoverable failures, especially file, target, breakpoint, data, and command APIs. It is the public bridge for LLDB private `Status`.

## Risks
Lazy allocation means default-constructed errors represent success; callers must not use `operator bool()` as "failure" without checking semantics. Varargs formatting must remain safe. Structured error data may be absent even on failures.

## Test/Build Signals
Tests should cover default success, string and errno errors, clear/reset, moved `Status`, error type/code, formatted strings, structured data propagation, and description output.
