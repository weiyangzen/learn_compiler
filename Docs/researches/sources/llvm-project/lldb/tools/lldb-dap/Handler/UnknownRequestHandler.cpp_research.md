# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/UnknownRequestHandler.cpp

## Purpose
This handler is the fallback for unsupported or unrecognized requests. It returns a protocol error indicating the request is not supported.

## Important APIs/Data Structures
- `UnknownRequestHandler::Run` accepts `protocol::UnknownArguments`.
- The return type is `llvm::Error`, using `DAPError` to represent unsupported behavior.

## Control Flow
The handler unconditionally constructs and returns a `DAPError` with the message `unsupported request`. There is no adapter state lookup, request inspection, or side effect.

## Dependencies
The file depends on `DAPError.h`, protocol request definitions, and `RequestHandler.h`. It uses LLVM error construction.

## Integration Points
The request dispatch layer can route commands without a registered handler here, producing a structured failure response rather than silently ignoring the request.

## Risks
The message is intentionally generic, so clients and users do not receive the unsupported command name from this file. Any richer diagnostics must be added in dispatch or by extending this handler's inputs.

## Test/Build Signals
Tests should verify that unknown commands produce a failed response and no side effects. Build coverage is minimal: it needs `DAPError` and handler registration/dispatch to compile.
