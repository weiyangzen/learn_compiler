# Research: sources/llvm-project/lldb/source/Target/Statistics.cpp

## Purpose
`Statistics.cpp` serializes LLDB debugger, target, module, command, memory, plugin, signal, breakpoint, source-map, and summary-provider statistics to JSON. It also resets collected statistics and tracks launch/attach timing milestones.

## Important APIs and Data Structures
- `StatsSuccessFail::ToJSON`, `ModuleStats::ToJSON`, `ConstStringStats::ToJSON`, `SummaryStatistics::ToJSON`, and `SummaryStatisticsCache::ToJSON` produce structured JSON fragments.
- `TargetStats` collects target-local counters and timings, including expression/frame-variable counts, launch/attach timing, source-map counters, module identifiers, breakpoint statistics, signals, stop count, dynamic-loader plugin name, core file, and summary-provider cache.
- `DebuggerStats::ReportStatistics` builds the top-level JSON report from one target or all allocated modules/targets depending on options.
- `DebuggerStats::ResetStatistics` clears module statistics and target statistics.
- `StatisticsOptions` controls summary-only mode, module inclusion, target inclusion, loading all debug info for size accounting, transcript inclusion, and plugin inclusion.

## Control Flow
JSON helpers skip empty strings and repair invalid UTF-8 before emitting string fields. `TargetStats::ToJSON` optionally collects target module identifiers, emits target-local metrics unless summary-only mode is requested, walks normal and internal breakpoint lists under their mutexes, counts shared-library-event breakpoint hits, and appends process-derived fields when a process exists.

`DebuggerStats::ReportStatistics` locks the global module allocation collection, selects either the target image list or every allocated module, and loops through modules to aggregate symbol-table timings, debug-info timings, cache hit/save counts, DWO counts, debug-info byte sizes, stripped status, symbol counts, type-system statistics, variable-error flags, and incomplete-type flags. If requested, it emits per-module JSON records. It then appends targets, total symbol locator times, const-string memory stats, command-interpreter stats, modules, transcript JSON, and plugin JSON based on options.

Resetting statistics walks the same target-specific or global module set, resets each module, and then resets either the selected target or every debugger target. Target launch/attach and first-stop setters record timestamps only for the first relevant stop.

## Dependencies
The file depends on `Debugger`, `CommandInterpreter`, `Target`, `Process`, `DynamicLoader`, `UnixSignals`, `BreakpointList`, `Breakpoint`, `Module`, `SymbolFile`, `Symtab`, type-system statistics, `PluginManager`, `StructuredData`, LLDB logging, and LLVM JSON utilities.

## Integration Points
The `statistics` command layer calls these report/reset APIs through debugger and target objects. Targets expose `ReportStatistics` and `ResetStatistics` through their `TargetStats`. Modules, symbol files, type systems, breakpoints, command interpreter transcripts, summary providers, Unix signal tables, dynamic loaders, and plugins all contribute data to a single JSON contract consumed by tests and external tooling.

## Risks
Statistics reporting can trigger work when `load_all_debug_info` is enabled because debug-info size queries may load more data. Holding the global module allocation mutex while asking modules, symbol files, and type systems for statistics requires care to avoid new lock-order dependencies. Output keys are an external contract; renaming or changing summary-only behavior can break consumers.

Transcript inclusion serializes structured data and parses it back into LLVM JSON, so invalid transcript JSON is logged and omitted. Pointer values are used as module identifiers, which are stable only within the current process. Invalid UTF-8 paths/triples are normalized, so tests should not assume byte-preserving strings in JSON.

## Test/Build Signals
Build signals include LLVM JSON support and all Target/Core/Symbol dependencies. Tests should cover `statistics dump` with summary-only, include-targets, include-modules, transcript, plugin, and load-all-debug-info options; `statistics reset`; per-target versus global reporting; breakpoint/internal-breakpoint statistics; shared-library-event hit counts; module cache counters; DWO counts; type-system statistics; source-map counters; and invalid UTF-8 string handling.
