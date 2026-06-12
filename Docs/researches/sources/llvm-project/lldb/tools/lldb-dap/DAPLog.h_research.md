# Research: sources/llvm-project/lldb/tools/lldb-dap/DAPLog.h

## Purpose
Declares logging helpers for lldb-dap and macros that make call-site logging concise.

## Important APIs/data structures
Defines `DAP_LOG`, `DAP_LOG_ERROR`, class `Log`, `Log::WithPrefix`, `Emit`, and `FormatError`. `Log` wraps a raw stream plus shared mutex and optional prefix.

## Control flow
Macros format messages with `llvm::formatv`; `DAP_LOG_ERROR` consumes an `llvm::Error` only when present. `WithPrefix` returns another `Log` sharing the same stream/mutex.

## Dependencies
Uses LLVM string/error/format/raw-stream support and standard mutex/string.

## Integration points
Used by DAP transport, event handling, session management, and request/response diagnostics. `DAP_LOG_ERROR` is important because LLVM errors must be consumed.

## Risks
Macros evaluate formatting arguments at call sites and consume errors. Passing an error needed later would be a bug. Shared stream/mutex lifetimes must outlive prefixed `Log` copies.

## Test/build signals
Compilation catches macro type expectations. Unit-style checks should verify error consumption and prefixed output formatting.
