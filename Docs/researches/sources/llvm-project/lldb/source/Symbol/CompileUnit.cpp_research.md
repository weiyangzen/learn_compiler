# Research: sources/llvm-project/lldb/source/Symbol/CompileUnit.cpp

## Purpose
`CompileUnit.cpp` implements LLDB's per-translation-unit symbol object. It owns or lazily requests compile-unit metadata such as language, functions, line tables, debug macros, variables, imported modules, and support files, and it resolves source locations into `SymbolContext` entries.

## Important APIs/data structures
- `CompileUnit` derives from `ModuleChild` and `UserID`; it stores `m_user_data`, language state, parse flags, the primary `SupportFile`, `SupportFileList`, function map, line table, debug macros, variables, imported modules, and optimization state.
- `GetLanguage()`, `GetLineTable()`, `GetDebugMacros()`, `GetVariableList()`, `GetImportedModules()`, and `GetSupportFiles()` are lazy parse entry points that delegate to the module's `SymbolFile`.
- `AddFunction()`, `FindFunctionByUID()`, `ForeachFunction()`, and `FindFunction()` manage and query the `m_functions_by_uid` map.
- `FindLineEntry()` and `ResolveSymbolContext()` map `SourceLocationSpec` values to line entries and richer symbol contexts.
- `FindFileIndexes()` is a local helper that finds compatible support-file indexes, optionally using realpath prefixes.

## Control flow
Construction records the module, user data, primary file, language, parse flags, and support files. Lazy getters set a parsed flag before calling the `SymbolFile` parser to prevent repeated parsing. Function lookup forces `ParseFunctions()` when it needs the complete function set. `ResolveSymbolContext()` first checks file and inline-search eligibility, handles compile-unit-only lookups, finds matching support-file indexes, enables debug info loading, queries the line table, optionally scans inline call-site blocks when a direct line-table match did not satisfy the requested line/column, and then appends either line-entry-only contexts or address-resolved contexts. If address resolution maps to a different compile unit or fails, it falls back to the compile unit and line entry already found.

## Dependencies
The file depends on `Module`, `SymbolFile`, `LineTable`, `VariableList`, `Language`, `SupportFileList`, `SourceLocationSpec`, `SymbolContext`, `SymbolContextList`, `Block`, `Function`, `InlineFunctionInfo`, `Declaration`, and LLVM sorting/function utilities.

## Integration points
Compile units are central to module symbol resolution. `Function` objects point back to their `CompileUnit`, line breakpoints and source lookup use `ResolveSymbolContext()`, variable and imported-module queries flow through the module's `SymbolFile`, and line tables supplied by `LineTable.cpp` become address/source mappings for disassembly, stepping, breakpoints, and source display.

## Risks
The lazy parse flags are stateful; setting a flag before a parser succeeds prevents repeated attempts. Inline call-site resolution assumes inlined functions contribute non-call-site line-table entries and can miss functions represented only by call-site entries. Multiple support files with compatible paths require careful file-index handling. Bad debug info can resolve a line-table address to a different compile unit, which this file mitigates by falling back to the known line entry. `GetVariableList(true)` asserts that module context exists and assumes a symbol file is available.

## Test/build signals
Useful signals include compile-unit dumping without forcing extra parsing, language/support-file/line-table lazy parsing, source lookup with exact and sliding line matching, column matching, duplicate basename support files, inline call-site breakpoints, missing line-table fallback, bad address-to-CU resolution warnings, imported-module parsing, and optimized compile-unit detection through `SymbolFile::ParseIsOptimized()`.
