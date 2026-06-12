# Research: sources/llvm-project/lldb/tools/lldb-dap/SourceBreakpoint.cpp

## Purpose

`SourceBreakpoint.cpp` implements lldb-dap source breakpoint and logpoint behavior. It creates LLDB breakpoints from file paths or adapter-provided assembly sources, applies base breakpoint settings, parses logpoint messages, and handles logpoint hit callbacks without stopping execution.

## Important APIs and Data Structures

- `SourceBreakpoint::SetBreakpoint` is the main entry point for creating the underlying `SBBreakpoint`.
- `CreatePathBreakpoint` creates a location breakpoint from source path, line, and column.
- `CreateAssemblyBreakpointWithSourceReference` maps an active `sourceReference` to an instruction address.
- `CreateAssemblyBreakpointWithPersistenceData` recreates assembly breakpoints from saved module and symbol information.
- `SetLogMessage`, `FormatLogText`, and `AppendLogMessagePart` parse logpoint text into raw text and expression parts.
- `BreakpointHitCallback` evaluates logpoint expressions and sends console output while returning `false` to avoid stopping.

## Control Flow

Construction copies the DAP line, optional column, condition, hit condition, and log message. `SetBreakpoint` locks the LLDB API mutex, rejects line zero, chooses assembly or path creation based on `Source::sourceReference`, parses logpoint text when present, and delegates common breakpoint setup to the base class. Logpoint parsing first finds top-level matched brace ranges, then splits the message into raw text and expression spans. On hit, expressions are resolved first as variable paths in the selected frame and then by expression evaluation.

## Dependencies

The implementation depends on `SourceBreakpoint.h`, breakpoint base classes, `DAP.h`, `JSONUtils.h`, LLDB breakpoint, file spec, frame, instruction, mutex, symbol, target, thread, and value APIs, plus LLVM error and string utilities. It calls `VariableDescription` to format evaluated logpoint expression values.

## Integration Points

This class is used by `setBreakpoints` request handling for DAP `SourceBreakpoint` entries. It integrates with DAP source references for disassembly views, persistence data carried in `Source::adapterData`, LLDB target breakpoint APIs, adapter output events, and shared breakpoint condition/hit-condition handling in the base classes.

## Risks

Assembly breakpoints without a valid symbol are explicitly unsupported. `CreateAssemblyBreakpointWithSourceReference` treats the requested line as a 1-based instruction index within a symbol and depends on stable source-reference address tracking. Persistence-data creation subtracts one from `m_line`, so invalid or zero lines would be dangerous without the earlier guard. Logpoint parsing handles nested and imbalanced braces but treats matched outer braces as expressions, so user escaping expectations must match this parser. Expression evaluation in a logpoint can have side effects when variable-path lookup fails.

## Test and Build Signals

Signals include successful source breakpoint creation by path, rejection of line zero, verified assembly breakpoints from active and persisted sources, correct conditional and hit-count behavior inherited from the base class, logpoint output with escape sequences and interpolated values, and continued execution after logpoint hits.
