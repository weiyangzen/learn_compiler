# Research: sources/llvm-project/lldb/source/API/SBTrace.cpp

## Purpose

`SBTrace.cpp` implements the public trace-session wrapper. It lets clients load post-mortem traces, create cursors for traced threads, save traces, inspect start-configuration help, and start or stop live tracing.

## Important APIs and Data Structures

- `SBTrace` stores a `TraceSP` in `m_opaque_sp`.
- `LoadTraceFromFile()` calls `Trace::LoadPostMortemTraceFromFile()`.
- `CreateNewCursor()` returns `SBTraceCursor` for a valid trace and thread.
- `SaveToDisk()` writes a trace bundle and returns the trace description file.
- `Start()` and `Stop()` operate globally or on a single thread ID using `SBStructuredData` configuration.

## Control Flow

Each API validates the trace pointer, converts LLVM errors into `SBError`/`Status`, and returns empty SB objects on failure. Loading uses the debugger reference and trace description file. Cursor creation validates both trace and thread before delegating to the private trace. Start/stop thread overloads convert `SBThread` to its thread ID vector.

## Dependencies

The implementation depends on private `Trace`, `Process`, structured data, API wrappers for debugger, file specs, structured data, thread, trace cursor, and SB errors. It uses LLVM `Expected`/`Error` conversion and instrumentation.

## Integration Points

`SBTrace` is obtained from `SBTarget::GetTrace()` or `CreateTrace()` and feeds `SBTraceCursor` for inspection. It connects public API clients to trace plugins that implement load, save, start, stop, and cursor creation.

## Risks

Configuration schema and behavior are trace-plugin specific; this wrapper only transports structured data and error text. The single-thread start/stop paths rely on `SBThread::GetThreadID()` and do not independently verify that the thread belongs to the trace's target. Invalid traces are reported through errors rather than assertions.

## Test/Build Signals

Runtime signals include loading saved trace bundles, creating cursors for traced threads, saving compact and non-compact bundles, start/stop error propagation, and invalid-trace handling. Build signals are compatibility with private trace plugin interfaces and structured-data wrappers.
