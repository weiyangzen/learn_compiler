# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/Breakpad/SymbolFileBreakpad.h

## Purpose
Declares the Breakpad symbol-file plugin and its private caches/helpers. The class adapts Breakpad debug records to LLDB's `SymbolFileCommon` interface.

## Important APIs/data structures
`SymbolFileBreakpad` overrides symbol-file methods for abilities, compile units, functions, line tables, support files, blocks, symbol-context resolution, function lookup, symbol addition, parameter stack size, unwind-plan lookup, and debug-info size. It declares nested `Bookmark`, `LineIterator`, and `CompUnitData`. `CompUnitMap` and `UnwindMap` are `RangeDataVector` maps from file-address ranges to compile-unit or unwind metadata. Persistent optional caches include all files, compile-unit data, inline origin names, CFI/Windows unwind maps, and a bump allocator.

## Control flow
The public interface provides lazy parsing hooks. Private methods parse file records, CU data, line/support data, inline origins, and unwind data on demand. `LineIterator` and `Bookmark` let later parsing resume at the exact source record for a function or unwind entry without retaining full line strings in every cache entry.

## Dependencies
The header depends on Breakpad record declarations, LLDB `LineTable`, `PostfixExpression`, `SymbolFile`, `UnwindPlan`, and `FileSpecList` APIs, plus `<optional>`. It also uses LLVM RTTI conventions via `ID`, `isA`, and `classof`.

## Integration points
`CreateInstance` constructs the plugin for an object file, while `GetPluginNameStatic` identifies it as `breakpad`. The plugin is integrated with LLDB's module symbol vendor and object-file stack through the `SymbolFileCommon` virtual methods.

## Risks
Most source-language and type-system functions intentionally return empty or unsupported results, so clients must not expect Breakpad to provide full debug information. Cache invalidation is limited; copied `CompUnitData` resets derived line/support data but retains bookmarks. The class relies on module mutex locking in the implementation for mutable shared state.

## Test/build signals
Compile-time signals include correct override matching and successful linkage against Breakpad record support. Runtime signals include `CalculateAbilities` returning `CompileUnits | Functions | LineTables` for Breakpad object files and lazy cache population producing stable answers across repeated symbol queries.
