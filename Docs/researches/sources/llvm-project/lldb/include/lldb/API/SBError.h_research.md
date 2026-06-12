# Research: sources/llvm-project/lldb/include/lldb/API/SBError.h

## Purpose
`SBError` is the public error/status wrapper for LLDB APIs. It carries human-readable error text, numeric code, error type, and structured diagnostic data.

## Important APIs and Data Structures
Methods include `GetCString`, `Clear`, `Fail`, `Success`, `GetError`, `GetErrorData`, `GetType`, `SetError`, `SetErrorToErrno`, `SetErrorToGenericError`, `SetErrorString`, printf-style `SetErrorStringWithFormat`, validity, and `GetDescription`. Storage is `std::unique_ptr<lldb_private::Status>`.

## Control Flow
APIs either return or fill `SBError`. Clients test `Success`/`Fail`, inspect text/data/code, or set errors for command/plugin APIs. The wrapper lazily creates private status storage as needed.

## Dependencies
The header includes `SBDefines.h` and references `SBStructuredData`, `SBStream`, scripting bridges, and many friend SB classes.

## Integration Points
It is used across breakpoint, command, data, debugger, platform, process, target, trace, value, and watchpoint APIs. It is the standard error propagation mechanism for the SB layer.

## Risks
`IsValid` means an underlying status object exists, not necessarily failure. Callers should use `Success`/`Fail` for outcome. Returned C strings are owned by the `SBError`, so lifetime matters.

## Test/Build Signals
Tests should cover empty success, explicit failures, errno/generic errors, formatted strings, structured data, descriptions, and lifetime of returned strings. Header compile and SWIG varargs binding behavior are signals.
