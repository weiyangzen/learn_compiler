# Research: sources/llvm-project/lldb/source/Commands/CommandObjectTrace.cpp

## Purpose
`CommandObjectTrace.cpp` implements LLDB's top-level `trace` command family for loading, saving, dumping, and inspecting schemas for processor trace sessions. It also implements proxy logic used by trace commands that delegate to the current trace plugin.

## Important APIs/Data Structures
The main classes are `CommandObjectTraceSave`, `CommandObjectTraceLoad`, `CommandObjectTraceDump`, `CommandObjectTraceSchema`, and `CommandObjectTrace`. Each subcommand has a small `CommandOptions` type backed by generated option definitions from `CommandOptions.inc`.

Trace persistence uses `Trace::LoadPostMortemTraceFromFile`, `Trace::SaveToDisk`, `Trace::FindPluginSchema`, `PluginManager::GetTraceSchema`, and target trace access through `Process::GetTarget().GetTrace()`. Proxy behavior is implemented by `CommandObjectTraceProxy::DoGetProxyCommandObject` and `GetProxyCommandObject`.

## Control Flow
`trace save` requires a traced, paused process and exactly one bundle directory. It resolves the path, obtains the process target trace, calls `SaveToDisk`, and reports the generated `trace.json` description file. `trace load` accepts one trace description JSON path and calls `Trace::LoadPostMortemTraceFromFile`; verbose mode reports the plugin name. `trace dump` currently contains a placeholder that succeeds if its local `Status` remains successful. `trace schema` prints either all registered trace schemas or the schema for a named plugin.

The `CommandObjectTrace` constructor registers `load`, `dump`, `save`, and `schema`. `CommandObjectTraceProxy` resolves the current process, optionally requires a live debug session, creates or obtains the target trace plugin, then returns a delegate command from the subclass-specific `GetDelegateCommand`.

## Dependencies
The file depends on command infrastructure, option parsing, `Debugger`, `PluginManager`, `Process`, `Trace`, filesystem path handling, LLVM JSON and memory buffer headers, and LLVM `Expected`/error utilities. The proxy depends on the `CommandObjectTrace.h` declaration.

## Integration Points
Top-level command registration exposes `trace`. `trace load` integrates post-mortem traces with the debugger by creating a `TraceSP` from a bundle description. `trace save` writes trace bundles that `trace load` can later consume. `trace schema` exposes plugin schemas registered with `PluginManager`. `CommandObjectTraceProxy` is reused by plugin-specific live trace commands, including thread trace start behavior in `CommandObjectThread.cpp`.

## Risks
`trace dump` is a stub and may give a success status without useful output. `trace save` assumes the process is already traced and paused through command flags, but plugin-level save errors still need clear reporting. Proxy command lookup caches a delegate pointer only after successful resolution and stores the error string otherwise; callers must handle unsupported proxy commands through the base proxy behavior. Schema output depends on plugin registration order and availability.

## Test/Build Signals
Build coverage should catch drift in `Trace` and `PluginManager` APIs and generated option names. Runtime tests should cover load argument validation, invalid bundle files, verbose load output, save to new/existing directories, compact save mode, schema for known and unknown plugins, `schema all`, and proxy behavior when no process, non-live process, or unsupported tracing is present.
