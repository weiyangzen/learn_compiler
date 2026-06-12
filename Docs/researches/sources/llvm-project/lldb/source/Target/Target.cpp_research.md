# Research: sources/llvm-project/lldb/source/Target/Target.cpp

## Purpose

`Target.cpp` implements LLDB's private `Target` object: the mutable debugging session state that ties a debugger, platform, executable modules, process, breakpoints, watchpoints, expression context, section load history, hooks, settings, tracing, and target events together. It also implements `TargetProperties`, target event payloads, hook subclasses, and expression option helpers.

## Important APIs/Data Structures

- `Target` owns or coordinates `Debugger`, `PlatformSP`, `Arch`, `ModuleList m_images`, `SectionLoadHistory`, public and internal `BreakpointList`s, `WatchpointList`, `ProcessSP`, cached search filters, `PathMappingList`, `SourceManager`, stop hooks, unified hooks, scripted frame-provider descriptors, trace state, statistics, and target labels/session IDs.
- Breakpoint APIs include the overload set for `CreateBreakpoint`, `CreateSourceRegexBreakpoint`, `CreateFuncRegexBreakpoint`, `CreateExceptionBreakpoint`, `CreateScriptedBreakpoint`, breakpoint names, resolver overrides, serialization, and ID-based enable/disable/remove.
- Watchpoint APIs include `CreateWatchpoint`, bulk enable/disable/remove/ignore/clear operations, and ID-based operations that synchronize with the live `Process`.
- Module and address APIs include `SetExecutableModule`, `GetOrCreateModule`, `ClearModules`, `ModulesDidLoad`, `SymbolsDidLoad`, `ModulesDidUnload`, `ResolveLoadAddress`, `SetSectionLoadAddress`, and section unload helpers.
- Process APIs include `CreateProcess`, `DeleteCurrentProcess`, `CleanupProcess`, `Launch`, `Attach`, remote executable installation, trace creation, and file-action finalization.
- Expression and language APIs include scratch type-system lookup, persistent variables and symbols, `GetUserExpressionForLanguage`, `CreateUtilityFunction`, `EvaluateExpression`, REPL creation, register type creation, and `EvaluateExpressionOptions`.
- Hook-related data structures include legacy `StopHook` subclasses, newer `Hook` subclasses, command-backed and scripted implementations, trigger masks for module load/unload and process stop, and filtering by symbol context or thread specifier.
- `TargetProperties` mirrors `target.*` settings into `ProcessLaunchInfo` and exposes debugger-visible controls for architecture, launch arguments/environment, source/object maps, expression behavior, formatting, module loading, script loading, stdio, hardware breakpoints, and auto-install behavior.

## Control Flow

Construction initializes broadcaster event names, registers with the broadcaster manager, assigns a unique target ID/session name, sets architecture/platform state, and populates launch info from settings. Destruction and `Destroy()` tear down the process, modules, load-history, breakpoint/watchpoint state, hooks, REPLs, platform, architecture, and dummy signal overrides.

Process lifecycle paths first clean up any existing process. `CreateProcess` asks the process plugin manager for a plugin instance. `Launch` finalizes stdio actions, chooses platform-mediated debugging when available, otherwise creates or reuses a process plugin, hijacks events through the first stop, runs initial stop hooks, and resumes or reports exit/error state according to synchronous mode and stop-at-entry. `Attach` similarly chooses platform attach or process-plugin attach, waits for the initial stop in synchronous mode, runs stop hooks, and destroys the process on failed stop.

Breakpoint creation normalizes source maps, inline/skip-prologue/move-to-nearest-code settings, module and compile-unit filters, and language defaults before constructing a resolver. The generic `CreateBreakpoint(SearchFilterSP &, BreakpointResolverSP &, ...)` applies resolver overrides for non-internal breakpoints, honors forced hardware breakpoint settings, creates the `Breakpoint`, adds it to the correct list, resolves locations, and updates the last-created user breakpoint. Watchpoint creation validates live-process state, address, size, type, and hardware-slot support, fixes addresses through the ABI, de-duplicates exact-address watchpoints, adds the watchpoint to the target list, then enables it in the process.

Module flow centers on `SetExecutableModule` and `GetOrCreateModule`. Setting an executable clears old modules, records telemetry, appends the executable, derives architecture if needed, recursively discovers dependent modules, resolves them through the platform/shared module cache in parallel, and broadcasts load notifications. `GetOrCreateModule` applies object path remapping, locate-module callbacks, image search paths, shared-module lookup, platform module resolution, object-file type validation, target-list replacement of stale modules, symbol-file attachment, and orphan cleanup. Load/unload/symbol notifications update breakpoints, process runtimes, scripting resources, formatters, hooks, scratch type systems, section load history, and broadcasts.

Memory and instruction reads first resolve raw addresses against file or load addresses, prefer read-only object-file data when allowed, fall back to live process memory when possible, and preserve partial file-cache reads if live memory fails. Integer, pointer, C-string, wide-string, and instruction helpers layer on top of `ReadMemory` and architecture byte-order/opcode metadata.

Expression flow builds an `ExecutionContext`, suppresses stop hooks while evaluating, fast-paths persistent variables such as `$0`, adjusts options when a scripted frame provider is active, delegates to `UserExpression::Evaluate`, and updates target expression statistics. Scratch type systems are selected from language support, with unknown/assembly defaulting to C when possible.

Hook execution collects active legacy stop hooks and unified process-stop hooks, identifies threads that stopped for a reason, avoids duplicate execution for one natural stop, runs matching hooks with async output, handles auto-continue and already-continued cases, and resumes only when no hook requested a stop. Module hooks are copied before iteration so callbacks can mutate hook lists safely.

## Dependencies

The file depends on LLDB breakpoint, core, data formatter, expression, host, interpreter, symbol, target, utility, and plugin interfaces. Key collaborators include `Debugger`, `Platform`, `Process`, `Thread`, `StackFrame`, `Module`, `ModuleList`, `ObjectFile`, `Language`, `LanguageRuntime`, `TypeSystem`, `ABI`, `Disassembler`, `SearchFilter`, `BreakpointResolver` variants, `ScriptInterpreter` hook interfaces, `UnixSignals`, `SectionLoadHistory`, `StructuredData`, `Telemetry`, and generated `TargetProperties.inc` property definitions. LLVM dependencies provide `Expected`/`Error`, `scope_exit`, `SetVector`, thread-pool task groups, formatting, JSON, and ADT utilities.

## Integration Points

`Target` is created by `TargetList` and consumed by command objects and SB API wrappers as the central private model for a debug target. It integrates with platforms for executable resolution, remote installation, module lookup, safe auto-load paths, environment inheritance, and process launch/attach. It integrates with process plugins for process state, memory, watchpoints, tracing, synchronous resume, event hijacking, and section load state. It integrates with module/object/symbol plugins for executable loading, dependency discovery, debug-info validation, source mapping, and entry-point lookup.

Breakpoint and watchpoint commands, API calls, and scripting hooks all land here for target-owned state changes and broadcasts. Expression evaluation and REPL workflows use the target to locate scratch type systems, persistent state, source managers, architecture plugins, and execution contexts. Settings code integrates global target defaults, per-target copies, process settings, launch info, and generated property tables. Event consumers receive target broadcasts for breakpoint changes, module loads/unloads, symbols loaded, watchpoint changes, and new-target creation.

## Risks

Concurrency is a major risk: target state is shared across API callers, process private-state threads, module notifications, hook callbacks, and background dependency loading. Lock ordering around target mutexes, module-list locks, watchpoint-list locks, frame-provider descriptor locks, and process state must remain narrow and intentional.

Address handling is subtle because raw addresses can mean file addresses before launch, load addresses after sections are loaded, historical load addresses by stop ID, ABI-adjusted code/data addresses, or object-file cache offsets. Regressions can break memory reads, breakpoints, disassembly, pointer reads, and module-load commands.

Process launch and attach are user-visible and plugin-sensitive. Event hijacking must be restored, first-stop rebroadcasting must preserve async behavior, stop hooks should not run during expression evaluation, and scripted-process launch info must be saved without affecting normal processes.

Module replacement and unload behavior can invalidate type systems, persistent variables, breakpoints, formatters, scripting resources, and section-load history. Remote and locate-module callbacks can return partial module/symbol-file combinations, so error propagation and fallback order matter.

Hook and script integration crosses into user commands and script interpreters. Hooks can delete or mutate hook lists while running, request continue, or accidentally resume the process; the local copy-and-result handling is part of the behavioral contract.

`TargetProperties` callbacks mutate `ProcessLaunchInfo` as settings change. Adding properties or changing defaults can silently affect launch behavior, expression parsing, formatting, source maps, auto-load security, or hardware breakpoint selection.

## Test/Build Signals

Build signals include this translation unit compiling with generated `TargetProperties.inc` and `TargetPropertiesEnum.inc`, all breakpoint resolver and scripted hook headers, process/platform APIs, and LLVM `Expected`/thread-pool utilities available.

Focused runtime signals include LLDB tests for target creation/destruction, launch and attach through platform and process plugins, remote executable installation, breakpoints by file/line/name/regex/address/script/exception, breakpoint serialization, breakpoint names and overrides, watchpoint creation and slot failures, module load/unload/replacement, dependent-module loading, source/object path remapping, memory reads from live process and file cache, disassembly, expression evaluation, persistent variables, REPL creation, stop hooks, target hooks, scripted frame providers, tracing, signal overrides, target settings propagation, target events, and statistics JSON.
