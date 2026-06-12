# Research: sources/llvm-project/lldb/include/lldb/API/SBTrace.h

## Purpose
`SBTrace` exposes trace collection and cursor creation for targets and processes. It supports start/stop operations at target or process/thread granularity and provides configuration help.

## Important APIs/Data Structures
Methods include `CreateNewCursor`, `GetStartConfigurationHelp`, `Start` for `SBTraceOptions` or `SBStructuredData`, `Stop` for process or thread lists, `operator bool`, and `IsValid`. It wraps `lldb::TraceSP`.

## Control Flow
A target creates or returns a trace object. Clients request help, start tracing with options/configuration, stop tracing for selected entities, and create cursors to read trace data.

## Dependencies
Includes `SBDefines.h`, `SBError.h`, and `SBTraceCursor.h`; uses process/thread targets, structured data, and trace options.

## Integration Points
Connected to `SBTarget::GetTrace`/`CreateTrace`, process/thread tracing, and `SBTraceCursor` for consumption.

## Risks
Trace support is plugin- and platform-dependent. Structured configuration schemas can vary by trace type, and stop/start scope must match process/thread availability.

## Test/Build Signals
Tests should cover invalid trace objects, configuration help, start/stop error paths, structured configuration validation, and cursor creation after trace data exists.
