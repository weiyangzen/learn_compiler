# Research: sources/llvm-project/lldb/source/Target/Trace.cpp

## Purpose
`Trace.cpp` implements the common trace abstraction for live and postmortem tracing. It loads trace bundles, finds trace plugins, starts and stops live tracing, refreshes live trace state, and routes binary trace-data reads to live process RPCs or postmortem files.

## Important APIs and data structures
- `Trace::LoadPostMortemTraceFromFile()` parses a JSON trace bundle description from disk.
- `Trace::FindPluginForPostMortemProcess()`, `FindPluginForLiveProcess()`, and `FindPluginSchema()` use `PluginManager`.
- `Trace::Storage` is updated by `GetUpdatedStorage()` and stores live data sizes, cached CPU data, postmortem file mappings, process lists, CPUs, and refresh errors.
- Helper `Lookup()` and `LookupAsPtr()` functions fetch values from dense maps and nested dense maps.
- `TraceGetBinaryDataRequest`, `TraceGetStateResponse`, and related packet structs connect to process trace APIs.

## Control flow
Postmortem loading reads a JSON file, parses it, extracts the `type`, and dispatches to the matching trace plugin. Live tracing requires a live process and delegates start, stop, state, and binary reads to process trace methods. `RefreshLiveProcessState()` runs only when the process stop ID changes: it clears storage, fetches JSON state, parses thread/CPU/process binary data sizes, logs warnings, and calls `DoRefreshLiveProcessState()` for plugin-specific refresh. Binary reads first validate advertised sizes for live thread/process data, cache live CPU data after first read, and use callbacks for both live and postmortem data.

## Dependencies
The file depends on LLVM JSON and memory buffers, `PluginManager`, `Debugger`, `Module`, `Function`, `ExecutionContext`, `Process`, `SectionLoadList`, `Thread`, `Stream`, `ConstString`, `FileSpec`, and trace packet definitions.

## Integration points
Trace plugins register creation callbacks and schemas with `PluginManager`. Live processes provide `TraceStart`, `TraceStop`, `TraceGetState`, and `TraceGetBinaryData`. Postmortem plugins fill file mappings through `SetPostMortemThreadDataFile()` and `SetPostMortemCpuDataFile()`. Dumpers and cursors consume the resulting trace object and binary-data callbacks.

## Risks
Live state caching is keyed to process stop ID, so stale data is possible if trace state changes without a stop-ID change. Live CPU binary data does not validate returned size through `GetLiveTraceBinaryData()` in this file, unlike thread and process data. Callback-based reads expose array references into memory buffers or cached vectors, so callbacks must not retain references beyond their valid lifetime. Error strings and plugin names are user-facing, including a misspelling in the invalid trace exporter path in another file.

## Test/build signals
Tests should cover missing or invalid trace bundle JSON, unknown plugin types, live-process guards on non-live processes, start/stop request forwarding, live state refresh and warning handling, size mismatch errors, postmortem file read errors, and CPU-data caching. Build coverage requires Target, Core, Utility, LLVM Support, and plugin-manager components.
