# Research: sources/llvm-project/lldb/include/lldb/Target/Trace.h

## Purpose

`Trace.h` declares LLDB's trace plug-in interface for loading, saving, starting, stopping, refreshing, and reading processor trace data for live and postmortem processes.

## Important APIs and Data Structures

- `Trace` derives from `PluginInterface` and `enable_shared_from_this`.
- Plug-in discovery APIs include `FindPluginForPostMortemProcess()`, `FindPluginForLiveProcess()`, `FindPluginSchema()`, and `LoadPostMortemTraceFromFile()`.
- Core virtual APIs include `Dump()`, `SaveToDisk()`, command-object factories, `GetSchema()`, `CreateNewCursor()`, `DumpTraceInfo()`, `IsTraced()`, `Start()`, and `DoRefreshLiveProcessState()`.
- Binary data APIs use `OnBinaryDataReadCallback` and `OnCpusBinaryDataReadCallback`.
- `Storage` records live data sizes/blobs, postmortem thread/cpu data files, traced CPUs, postmortem processes, and cached refresh errors.

## Control Flow

Clients find or load a trace plug-in, start tracing a live process or threads, and later stop tracing. Cursor creation exposes decoded trace streams per thread. Binary data requests dispatch to live gdb-remote data fetching or postmortem file reads. For live processes, `RefreshLiveProcessState()` caches state per stop id and calls the plug-in hook when new state appears.

## Dependencies

The header depends on `PluginInterface`, `Thread`, `TraceCursor`, `ArchSpec`, trace gdb-remote packet structures, structured data, JSON, `FileSpec`, `Process`, `Debugger`, `CommandInterpreter`, `ConstString`, LLVM `Expected/Error`, and dense maps.

## Integration Points

Trace plug-ins implement this interface. SBTrace and command objects consume it for user-facing trace commands. It integrates with live process gdb-remote packets, postmortem trace bundles, target/thread creation, trace cursors, and trace dump/export tooling.

## Risks

Live and postmortem paths share APIs but have different lifetimes and data ownership. Binary data callbacks receive non-persistent buffers, so consumers must not retain references. Cached refresh errors must be invalidated by stop id. Plug-ins must keep schema and saved bundle layout compatible.

## Test/Build Signals

Signals include successful plug-in registration/discovery, schema lookup, trace bundle load/save round trips, live start/stop requests, stable refresh across process stops, and correct callback behavior for thread/cpu/process binary data.
