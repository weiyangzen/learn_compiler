# Research: sources/llvm-project/lldb/source/Core/Debugger.cpp

## Purpose
`Debugger.cpp` implements the central `lldb_private::Debugger` object. It owns global debugger lifecycle, settings, plugin loading, command interpreter integration, target/platform lists, IO handlers, event handling, progress/diagnostic reporting, statusline updates, logging, REPL startup, telemetry, and build-configuration reporting.

## Important APIs/Data Structures
- Global state includes `g_debugger_list_ptr`, `g_thread_pool`, `g_unique_id`, `g_load_plugin_callback`, and property enum tables.
- `TestingProperties` wraps debug-only testing settings generated from `CoreProperties.td`.
- `Debugger::Initialize`, `Terminate`, `CreateInstance`, `Destroy`, `Clear`, and lookup helpers manage debugger lifetime and the global debugger list.
- Property accessors such as `GetPrompt`, `SetUseColor`, `GetFrameFormat`, `GetStopDisassemblyDisplay`, `GetUseSourceCache`, and `GetShowInlineDiagnostics` read/write generated settings.
- IO/event APIs include `SetInputString`, `SetInputFile`, `PushIOHandler`, `PopIOHandler`, `RunIOHandlers`, `StartEventHandlerThread`, `DefaultEventHandler`, `StartIOHandlerThread`, and `FlushProcessOutput`.
- Reporting APIs include `ReportProgress`, `ReportDiagnosticImpl`, `ReportWarning`, `ReportError`, `ReportInfo`, `ReportSymbolChange`, and handlers for progress and diagnostics.

## Control Flow
Process-wide initialization creates the debugger list and thread pool. `CreateInstance` constructs a `Debugger`, registers it, then loads system/user plugins and runs plugin debugger initialization. The constructor initializes generated properties, appends target/platform/symbol/language/interpreter property groups, creates the command interpreter, default platform, and dummy target, configures terminal/color behavior, and optionally registers diagnostics callbacks. `Clear` runs once, tears down IO/event threads, clears listeners, finalizes process targets, destroys targets, clears broadcasters, closes input, and clears the command interpreter.

Property writes flow through `SetPropertyValue`, which performs side effects for prompt changes, color changes, statusline changes, source-cache disabling, and script-loading policy changes. The default event handler subscribes to target, process, thread, command-interpreter, and debugger broadcaster events, then loops until a quit event. It dispatches process output and state changes, breakpoint updates, thread status changes, async command output, progress, diagnostics, and forwarding to an optional listener, then redraws the statusline with the most relevant execution context.

## Dependencies
This file integrates a broad set of LLDB subsystems: `Target`, `Process`, `Thread`, `CommandInterpreter`, `IOHandler`, `Statusline`, `SourceManager`, `PluginManager`, `Platform`, `Language`, `REPL`, `Diagnostics`, `Telemetry`, `StructuredData`, `FormatEntity`, logging handlers, and host/thread/file abstractions. It also depends on generated property descriptors from `CoreProperties.td`.

## Integration Points
The public API layer creates and destroys `Debugger` instances and supplies dynamic-plugin loading callbacks. The command interpreter is embedded and receives prompt/color/session side effects. Targets and processes broadcast into the debugger listener. The statusline and progress machinery consume debugger settings and execution context. Logging integrates through `EnableLog`, callback log handlers, and stream log handlers. `GetThreadPool` exposes the global debugger thread pool to other LLDB components.

## Risks
This file is a high-concurrency hub: global debugger-list locking, IO-handler stack locking, output flushing, statusline locking, progress tracking, event thread shutdown, and destroy callbacks all interact. Lifecycle order matters because `Clear`, `Destroy`, and `Terminate` can all run cleanup. Event forwarding and GUI mode skip some default output behavior, so changes can regress CLI or GUI clients differently. Property side effects are hand-coded rather than declarative, making new settings easy to forget. Terminal features depend on environment and TTY capability heuristics. Progress percent calculation uses integer division ordering and should be reviewed if precise percentages matter.

## Test/Build Signals
Signals include API tests for creating/destroying multiple debuggers, prompt/color/statusline setting changes, IO handler push/pop and EOF/interrupt paths, process stdout/stderr/state event display, async command output events, progress and diagnostic events, plugin loading, REPL language selection errors, log enablement, and build-configuration dictionary contents. Build failures often point to generated property enum drift, missing optional feature macros, or subsystem header/API changes.
