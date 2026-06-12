# Research: sources/llvm-project/lldb/source/API/SBTarget.cpp

## Purpose

`SBTarget.cpp` implements the largest public wrapper around `lldb_private::Target`. It exposes process launch/attach, module management, breakpoint/watchpoint management, symbol/type/global lookup, memory and instruction access, expression evaluation, tracing, statistics, and target metadata through LLDB's SB API.

## Important APIs and Data Structures

- `SBTarget` stores a `TargetSP` in `m_opaque_sp` and uses the target API mutex around most operations.
- Process APIs include `LaunchSimple()`, `Launch()`, `Attach*()`, `ConnectRemote()`, `LoadCore()`, `GetProcess()`, and launch-info/environment accessors.
- Breakpoint/watchpoint APIs create by location, name, regex, source regex, address, script, serialized file, and watch address; they also enumerate, find, enable, disable, and delete.
- Module and symbol APIs add/remove modules, resolve addresses, manage load addresses, find compile units, functions, symbols, global variables, and source managers.
- Type/value APIs include `FindFirstType()`, `FindTypes()`, `GetBasicType()`, `CreateValueFromAddress()`, `CreateValueFromData()`, `CreateValueFromExpression()`, and `EvaluateExpression()`.
- Trace and scripting APIs expose `GetTrace()`, `CreateTrace()`, scripted frame providers, breakpoint override hooks, and statistics collection.

## Control Flow

Most methods instrument entry, acquire or copy the `TargetSP`, validate it, and then lock `Target::GetAPIMutex()` before touching shared target state. Launch and attach methods translate SB launch/attach/listener objects into private launch or attach info, call the target, and wrap the resulting `ProcessSP`. Breakpoint and watchpoint creation methods normalize user filters and names, build private resolver/filter objects, and return SB wrappers around created IDs. Lookup APIs convert strings, file specs, module lists, and name-type masks into private query calls, then wrap results in SB containers. Expression and memory paths create execution contexts, options, and value objects before returning `SBValue` or byte counts.

## Dependencies

This file pulls in most of the public API layer plus private breakpoint, core, interpreter, symbol, target, utility, and value-object classes. Notable dependencies include `Debugger`, `Target`, `Process`, `Module`, `SearchFilter`, `RegularExpression`, `BreakpointList`, `VariableList`, `Disassembler`, `PluginManager`, `LanguageRuntime`, `ABI`, `StructuredData`, LLVM regex/format helpers, and LLDB instrumentation/logging.

## Integration Points

`SBTarget` is the central object created by `SBDebugger` and consumed by almost every debugging workflow. It owns the bridge to process control, target modules, breakpoints, source and symbol lookup, expression evaluation, tracing, and scripted extension points. Other SB classes such as `SBProcess`, `SBModule`, `SBBreakpoint`, `SBWatchpoint`, `SBThreadCollection`, `SBTrace`, and `SBValue` are frequently constructed from data accessed here.

## Risks

Concurrency is a primary risk: target state is mutable while processes run, so missing mutex coverage can create races or stale wrappers. Many APIs return empty SB objects plus `SBError` rather than throwing, so callers must check both. Regex/name matching behavior is user visible and can regress breakpoint or lookup semantics. Address-resolution and load-address APIs must distinguish file, load, and historical load addresses correctly. Scripted providers and breakpoint overrides cross into interpreter/plugin code and need careful error propagation.

## Test/Build Signals

Strong signals include LLDB API tests for launch/attach/core loading, breakpoint creation variants, watchpoints, module load-address changes, type/global lookup, expression evaluation, disassembly, trace creation, and statistics JSON. Build signals include successful compilation against broad private LLDB interfaces and no API-lock or ownership regressions from `TargetSP` use.
