# Research: sources/llvm-project/lldb/source/Symbol/SymbolFileOnDemand.cpp

## Purpose
`SymbolFileOnDemand.cpp` implements a decorator around a concrete `SymbolFile` that delays expensive debug-info hydration. Most debug-info APIs are skipped while disabled, while selected cheap or breakpoint-supporting APIs pass through. Certain symbol-table matches trigger hydration and then forward the original request.

## Important APIs/Data Structures
- `m_sym_file_impl` owns the wrapped symbol-file implementation.
- `m_debug_info_enabled` gates most behavior.
- `m_preload_symbols` remembers whether `PreloadSymbols` was requested before hydration.
- `SetLoadDebugInfoEnabled` flips the gate, calls `InitializeObject`, and replays preloading if needed.
- `FindGlobalVariables` and `FindFunctions` can consult the symtab before deciding to hydrate.
- `GetNumCompileUnits` and `GetCompileUnitAtIndex` intentionally pass through to support breakpoint hydration.

## Control Flow
Simple parse/query methods check `m_debug_info_enabled`; if false they log and return a neutral value such as `0`, `false`, `nullptr`, empty containers, or an error. Some methods perform diagnostic-only calls under logging to report what would have been parsed. `ParseSupportFiles`, debug-info size/statistics, reset-statistics, compile-unit count, and compile-unit access are allowed even while disabled.

Name-based global-variable lookup checks the symtab for a matching data symbol. Function lookup checks symtab regex/name indexes. If a match exists, the wrapper hydrates debug info and forwards to the wrapped symbol file. If no symtab match exists, the query returns without parsing debug info.

## Dependencies
The file depends on `SymbolFileOnDemand.h`, `Module`, `SymbolFile`, `Symtab`, `CompileUnit`, `Type`, `CompilerType`, `CompilerDecl`, `CompilerDeclContext`, `VariableList`, `RegularExpression`, `StackFrame`, `CallEdge`, `UnwindPlan`, and logging.

## Integration Points
`SymbolFile::FindPlugin` installs this wrapper based on global module-list settings and object-file type. It must preserve the `SymbolFile` interface well enough for modules, breakpoints, expression lookup, type lookup, unwind lookup, and statistics consumers. `Symtab` is the key low-cost prefilter used before hydration.

## Risks
- Returning neutral values before hydration can change behavior for consumers that do not expect on-demand skipping.
- Some logging paths call the wrapped parser just to report potential values; when logging is enabled this may perform work despite the gate.
- Hydration during lookup calls `InitializeObject` reentrantly relative to the original request.
- `GetAbilities` returns zero while disabled, which can affect downstream feature checks.
- Misses in the symtab prefilter can suppress debug-info parsing even when debug info would contain a richer match.

## Test/Build Signals
Tests should cover disabled neutral returns, pass-through APIs for support files and compile units, hydration on function/global symtab hits, no hydration on misses, preloaded-symbol replay, statistics pass-through, and behavior with logging enabled. Build signals include changes to the `SymbolFile` virtual interface that require forwarding methods here.
