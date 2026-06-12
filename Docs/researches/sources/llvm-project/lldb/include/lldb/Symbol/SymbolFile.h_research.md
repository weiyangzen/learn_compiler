# Research: sources/llvm-project/lldb/include/lldb/Symbol/SymbolFile.h

## Purpose
`SymbolFile.h` declares LLDB's debug-information plugin interface. A `SymbolFile` parses compile units, line tables, functions, blocks, variables, types, namespaces, call edges, unwind details, and debug-info statistics from an `ObjectFile`.

## Important APIs and Data Structures
`SymbolFile` inherits `PluginInterface` and uses ability bits (`CompileUnits`, `LineTables`, `Functions`, `Blocks`, `GlobalVariables`, `LocalVariables`, `VariableTypes`) for plugin selection. Core required APIs include plugin discovery, ability calculation, compile-unit enumeration, symtab access, language parsing, function/line/macro/support-file/type/block/variable parsing, type UID resolution, dynamic array info, type completion, address/source symbol-context resolution, type-system retrieval, object-file access, section-address invalidation, dumping, debug-info metrics/cache flags, and type creation/copying.

Optional APIs cover Xcode SDKs, all-language parsing, external module traversal, imported modules, declarations, global/function/type lookup, namespaces, call edges, symbol additions, unwind plans, parameter stack size, separate debug info reporting, DWO stats, compile options, and frame-variable error reporting.

`SymbolFile::ArrayInfo` describes dynamic array bounds/stride. `RegisterInfoResolver` abstracts register lookup for unwind-plan construction. `SymbolFileCommon` is the standard base for real implementations; it caches abilities and compile units, owns a `TypeList`, forwards symtab/object access, tracks debug-info cache/error flags, and provides `MakeType`/`CopyType`.

## Control Flow
Module loading selects a symbol-file plugin by calling `GetAbilities`/`CalculateAbilities` on candidates, then calls `InitializeObject` on the best parser. Consumers lazily request compile units and parse specific features as needed. Address/source lookup APIs fill `SymbolContext` or `SymbolContextList`. Type lookups use `TypeQuery`/`TypeResults` to avoid unnecessary realization. `GetFrameVariableError` wraps `CalculateFrameVariableError` and records a statistics flag when errors are found.

`SymbolFileCommon` lazily calculates compile-unit count and individual compile units via protected subclass hooks, stores created types in its owned `TypeList`, and protects module operations through module mutex conventions.

## Dependencies
The header depends on module lists, plugin infrastructure, source-location specs, compiler declaration/type wrappers, functions, source modules, symbol contexts, type/type-list/type-system interfaces, statistics, structured data, Xcode SDK data, LLVM dense/small sets, errors, mutexes, optional values, and unordered maps.

## Integration Points
`SymbolFile` connects `ObjectFile`, `SymbolVendor`, `Module`, `CompileUnit`, `LineTable`, `Function`, `Variable`, `Type`, `TypeSystem`, `Symtab`, `UnwindPlan`, frame-variable diagnostics, statistics, and separate debug-info reporting. `SymbolFileOnDemand` wraps this interface to defer heavy parsing.

## Risks
The interface is large and lazily evaluated, so plugins must maintain consistent state across many independent entry points. Ability bits must be cheap and accurate or plugin selection degrades. Type creation is owned by the symbol file; bypassing `MakeType` risks lifetime bugs. Module-lock expectations are explicit in debug builds. Optional defaults can hide unsupported features by returning empty values, so callers must distinguish "not supported" from "empty result".

## Test/Build Signals
Tests should cover plugin ability selection, compile-unit lazy parsing, address and source context resolution, type query matching and deduplication, variable error reporting, type-system binding, debug-info metrics/cache flags, separate debug-info metadata, section-address invalidation, and `SymbolFileCommon` type ownership. Build signals include all concrete plugins satisfying pure virtual methods and preserving module lock assertions.
