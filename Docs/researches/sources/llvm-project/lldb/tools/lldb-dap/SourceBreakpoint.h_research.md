# Research: sources/llvm-project/lldb/tools/lldb-dap/SourceBreakpoint.h

## Purpose

`SourceBreakpoint.h` declares the lldb-dap `SourceBreakpoint` class, which represents one requested source breakpoint or logpoint and owns the operations needed to create, update, and service its underlying LLDB breakpoint.

## Important APIs and Data Structures

- `SourceBreakpoint(DAP &, const protocol::SourceBreakpoint &)` binds a DAP request object to adapter state.
- `SetBreakpoint` creates the LLDB breakpoint for a given `protocol::Source`.
- `UpdateBreakpoint` updates mutable breakpoint state from a later request.
- `SetLogMessage`, `FormatLogText`, `AppendLogMessagePart`, and `NotifyLogMessageError` support logpoint parsing and diagnostics.
- Static `BreakpointHitCallback` is the LLDB hit callback used for logpoints.
- `LogMessagePart` stores either raw formatted text or an expression span.
- `m_log_message`, `m_log_message_parts`, `m_line`, and `m_column` hold request-specific state.

## Control Flow

The declared flow is creation from DAP data, LLDB breakpoint installation against a source, optional logpoint parsing, and callback-time output. Protected helpers split creation into normal path breakpoints, active assembly source-reference breakpoints, and persisted assembly breakpoints.

## Dependencies

The header depends on `Breakpoint.h`, `DAPForward.h`, DAP protocol types, LLDB `SBError`, LLVM `StringRef` and `Error`, and standard integer, string, and vector containers.

## Integration Points

`SourceBreakpoint` objects are managed by lldb-dap breakpoint request handling. They integrate with the adapter object for target access and output, with protocol `Source` objects for path or assembly identity, and with shared `Breakpoint`/`BreakpointBase` behavior for conditions, hit counts, and protocol conversion.

## Risks

The class stores callback baton state in the breakpoint object; lifetime must exceed LLDB callback use. `operator<` sorts only by line and column, so breakpoints in different files require external grouping by source. Column defaults use `LLDB_INVALID_COLUMN_NUMBER`, and downstream LLDB APIs must accept that sentinel. Log message parsing state must be refreshed whenever the log message changes.

## Test and Build Signals

Build signals include correct inheritance from `Breakpoint` and access to LLDB/LLVM types. Runtime signals include ordered source breakpoint handling, successful update of log messages, callback-driven logpoint output, and correct file-path versus assembly-source breakpoint creation.
