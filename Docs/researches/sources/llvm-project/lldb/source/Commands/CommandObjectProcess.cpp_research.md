# Research: sources/llvm-project/lldb/source/Commands/CommandObjectProcess.cpp

## Purpose
Implements LLDB's `process` multiword command and its live-process subcommands: launch, attach, continue, connect, detach, load, unload, signal, handle, status, interrupt, kill, plugin, save-core, and trace. The file is the command-layer bridge between user text and `Target`, `Process`, `Platform`, breakpoint, signal, core-file, and trace APIs.

## Important APIs/Data Structures
- `CommandObjectMultiwordProcess` registers every `process` subcommand.
- `CommandObjectProcessLaunchOrAttach::StopProcessIfNecessary` centralizes prompting and cleanup before replacing an existing process.
- `CommandOptionsProcessLaunch`, `CommandOptionsProcessAttach`, and local `CommandOptions` classes parse launch, attach, continue, detach, connect, load, save-core, status, and signal-handling options.
- `BreakpointIDList`, `BreakpointList`, `BreakpointSite`, and `BreakpointLocation` support `process continue --breakpoint`.
- `UnixSignalsSP` and target dummy-signal storage support `process signal` and `process handle`.
- `SaveCoreOptions` and `PluginManager::SaveCore` implement `process save-core`.
- `CommandObjectTraceProxy` and `TraceSP` route process tracing commands to trace plugins.

## Control Flow
The constructor loads all subcommands into the multiword command. Launch builds a `ProcessLaunchInfo`, merges target settings, handles scripted-process metadata, calls `Target::Launch`, synchronizes IO handler setup, and reports process state changes. Attach optionally creates a target, configures scripted metadata, calls `Target::Attach`, warns if executable or architecture changed, and can immediately continue.

Continue validates stopped state, optional ignore counts, optional continue-to-breakpoint lists, temporarily disables unrelated breakpoints or locations, resumes synchronously or asynchronously, then restores disabled breakpoints. Connect delegates to the selected platform's synchronous or asynchronous `ConnectProcess`. Load and unload call platform image load APIs. Signal, interrupt, kill, and detach are thin wrappers around process operations. Status prints process and thread state plus optional verbose crash/address-mask data. Handle parses signal policy mutations and updates either the live `UnixSignals` table or target dummy-signal defaults. Trace start delegates to the trace plugin; trace stop calls `Trace::Stop`.

## Dependencies
Depends on command interpreter classes, process launch/attach option groups, `Target`, `Process`, `Platform`, `Thread`, `StopInfo`, `UnixSignals`, `SaveCoreOptions`, `PluginManager`, `CommandObjectBreakpoint`, and `CommandObjectTrace`. Generated option tables come from repeated `#define LLDB_OPTIONS_*` inclusions of `CommandOptions.inc`.

## Integration Points
This is registered by LLDB's command initialization through `CommandObjectMultiwordProcess` from the paired header. It integrates with debugger async mode, target settings such as run arguments and environment, process plugin command proxies, target signal defaults, platform remote loading, and trace plugin command factories. Command status values communicate process-state changes back to the command interpreter.

## Risks
Process replacement is destructive and depends on confirmation policy, detach policy, and pending attach state. Continue-to-breakpoint temporarily mutates breakpoint enablement and must restore it on all paths. Signal handling has different semantics with and without a live process, especially when setting numeric signals. Launch and attach paths mix user options with target settings, so stale option object state or missing `OptionParsingStarting` coverage could leak settings between invocations. Async resume and IO handler synchronization are timing-sensitive.

## Test/Build Signals
Build coverage should compile this file with all referenced option tables in `CommandOptions.inc`. Behavioral tests should exercise launch/attach replacement prompts, continue-to-breakpoint restoration, signal policy changes with and without a process, remote connect errors, load/unload image tokens, save-core plugin/style selection, status verbose output, and trace start/stop plugin delegation.
