# Research: sources/llvm-project/lldb/tools/lldb-dap/DAPLog.cpp

## Purpose
Implements lldb-dap log emission.

## Important APIs/data structures
`Log::Emit` writes timestamped messages, optionally including source filename/line and a prefix. It locks a shared mutex around stream writes and flushes after every message.

## Control flow
Callers use `DAP_LOG` or `DAP_LOG_ERROR`; those macros call `Emit`, which formats `[HH:MM:SS.mmm]`, adds source and prefix metadata, writes the message, and flushes.

## Dependencies
Depends on LLVM chrono formatting, path utilities for filename extraction, raw streams, and `std::mutex`.

## Integration points
Used throughout DAP, event handling, session manager, and transport error paths to record diagnostics without interleaving concurrent writers.

## Risks
Logging is synchronous and flushes every message, so heavy logging can affect performance. Prefix composition is value-based, so callers must keep the backing stream/mutex alive.

## Test/build signals
Build validates LLVM formatting APIs. Practical tests can assert log lines contain timestamps, optional filename/line, prefixes, and non-interleaved output under concurrent calls.
