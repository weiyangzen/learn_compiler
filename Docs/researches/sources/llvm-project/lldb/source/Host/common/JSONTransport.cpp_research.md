# Research: sources/llvm-project/lldb/source/Host/common/JSONTransport.cpp

## Purpose
`JSONTransport.cpp` implements small LLVM error classes used by LLDB JSON transport and JSON-RPC-style code. It turns transport leftovers, invalid parameters, and unknown methods into typed errors with diagnostic text and error codes.

## Important APIs and Data Structures
The error classes are `TransportUnhandledContentsError`, `InvalidParams`, and `MethodNotFound`. Each defines a static `ID`, a `log(raw_ostream&)` method, and `convertToErrorCode`. `TransportUnhandledContentsError` stores leftover content; the other classes use method/context fields declared in the header.

## Control Flow
Errors are constructed with context, formatted when LLVM's error handling prints or logs them, and converted to standard error codes when callers need `std::error_code`. `MethodNotFound` maps to its JSON-RPC error code through the generic category.

## Dependencies
This file depends on `lldb/Host/JSONTransport.h`, LLDB `Status` and `Log` headers, and LLVM raw streams and string extras.

## Integration Points
The transport layer can return these errors from message parsing and dispatch paths. JSON-RPC handlers can specifically detect invalid parameters or missing methods instead of relying on plain string errors.

## Risks
These classes only encode error reporting; correctness depends on transport code creating them at the right boundary. Large unhandled content strings can make diagnostics noisy. Error-code category choices affect clients that compare only `std::error_code`.

## Test/Build Signals
Tests should check typed error identification, log text, conversion to `std::errc::bad_message` and `std::errc::invalid_argument`, and the JSON-RPC method-not-found code. Build signals are normal LLVM `ErrorInfo` support.
