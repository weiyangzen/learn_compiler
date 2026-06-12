# Research: sources/llvm-project/lldb/source/Symbol/SymbolFile.cpp

## Purpose
`SymbolFile.cpp` implements base symbol-file plugin selection, default no-op virtual methods, module-lock assertions, and common shared behavior for concrete symbol-file implementations. It chooses the best parser for an `ObjectFile`, optionally wraps it in `SymbolFileOnDemand`, manages compile-unit lazy parsing, and connects type systems back to the active symbol file.

## Important APIs/Data Structures
- `SymbolFile::FindPlugin` iterates `PluginManager::GetSymbolFileCreateCallbacks()` and selects the parser with the highest ability mask.
- `SymbolFile::GetModuleMutex` returns the owning module mutex.
- Default `ResolveSymbolContext`, `FindGlobalVariables`, `FindFunctions`, and `GetMangledNamesForFunction` implementations are empty.
- `SymbolFileCommon::GetSymtab` fetches the main object-file symtab and lets the symbol file add symbols.
- `SymbolFileCommon` lazily stores compile units in `m_compile_units`.
- `GetTypeSystemForLanguage` obtains a module type system and calls `SetSymbolFile(this)`.

## Control Flow
`FindPlugin` prepares section state when the candidate object file is not the module's main object file, then constructs every registered symbol-file plugin and compares ability masks. A parser with all abilities stops selection early. If global on-demand loading is enabled and the object type is executable, shared library, or debug info with nonzero abilities, the selected parser is wrapped in `SymbolFileOnDemand`. The selected parser is initialized and its object-file directory is registered for lazy source path remapping.

`SymbolFileCommon::GetNumCompileUnits` allocates a vector sized by `CalculateNumCompileUnits` on first use. `GetCompileUnitAtIndex` parses only the requested compile unit. `SetCompileUnitAtIndex` asserts that a slot is only populated once.

## Dependencies
The file depends on `Module`, `PluginManager`, `CompileUnit`, `ObjectFile`, `SymbolFileOnDemand`, `TypeMap`, `TypeSystem`, `VariableList`, logging, streams, structured data, and `<future>` for debug-only lock assertion.

## Integration Points
`SymbolVendor` calls `SymbolFile::FindPlugin` when adding an object-file representation. `ObjectFile::GetSymtab` and `SymbolFileCommon::GetSymtab` cooperate to merge main-object and symbol-file symbols. Module type systems are tagged with the symbol file for later type queries. Global module-list properties control whether on-demand wrapping is used.

## Risks
- Ability masks define parser choice; a plugin that overreports abilities can suppress a better parser.
- On-demand wrapping changes observable behavior for APIs that are skipped until hydration.
- `AssertModuleLock` is debug-only and expensive; release builds rely on caller discipline.
- Compile-unit population asserts against duplicate parsing but does not recover from it.
- Section creation for non-main object files must remain compatible with the module unified section list.

## Test/Build Signals
Tests should cover symbol-file plugin ranking, all-abilities early exit, on-demand wrapping conditions, compile-unit lazy parsing and bounds, added symbol-file symbols in the main symtab, type-system back references, and separate debug-info object-file section setup.
