# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ExceptionInfoRequestHandler.cpp

## Purpose
Implements DAP `exceptionInfo`, formatting stop, exception, sanitizer, crash, and runtime instrumentation details for a stopped thread.

## Important APIs/data structures
Defines formatter structs for UBSan, Main Thread Checker, and ASan reports; uses `RuntimeInstrumentReport`, `ExceptionInfoArguments`, `ExceptionInfoResponseBody`, `ExceptionDetails`, `SBThread`, `SBStructuredData`, and current exception APIs.

## Control flow
Validates thread ID, derives exception ID from stop reason or exception breakpoint filter, captures stop description, parses extended stop-info JSON into specialized reports when possible, appends crash info, formats current exception/backtrace, and adds runtime instrumentation backtraces as inner exceptions.

## Dependencies
Depends on `DAP`, `DAPError`, protocol request/type definitions, request framework, `SBAPIExtras`, LLDB thread/process/value APIs, and LLVM JSON/string/error utilities.

## Integration points
Uses `DAP::GetExceptionBPFromStopReason` and complements stopped events whose reason is exception or runtime instrumentation.

## Risks
Only specific runtime reports have custom formatting; unsupported instrumentation falls back to raw JSON. Large stack traces or crash data can produce verbose response bodies.

## Test/build signals
Tests should cover invalid thread IDs, signal stops, exception breakpoints, C++/ObjC exceptions, ASan/UBSan/MainThreadChecker reports, crash info, and nested instrumentation backtraces.
