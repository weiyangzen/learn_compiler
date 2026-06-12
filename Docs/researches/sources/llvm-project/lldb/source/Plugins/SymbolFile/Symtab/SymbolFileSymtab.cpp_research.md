# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/Symtab/SymbolFileSymtab.cpp

## Purpose
Implements a minimal `SymbolFile` plugin that derives debug-like information from an object file's normal symbol table when richer debug info is unavailable.

## Important APIs/data structures
Primary methods are `Initialize`, `CreateInstance`, `CalculateAbilities`, `CalculateNumCompileUnits`, `ParseCompileUnitAtIndex`, `ParseFunctions`, and address-based `ResolveSymbolContext`. It relies on `Symtab::IndexCollection`, `Symtab::AppendSymbolIndexesWithType`, `SortSymbolIndexesByValue`, `Symbol`, `CompileUnit`, `Function`, and `AddressRange`.

## Control flow
Initialization registers plugin `symtab`. Ability calculation scans the object symtab for source-file, code, data, and Objective-C class symbols, caching sorted indexes. Compile units are created only from source-file symbols. When there are no source-file symbols, `ParseFunctions` synthesizes functions from non-debug code symbols and infers sizes from explicit symbol size or the next symbol address.

## Dependencies
Depends on LLDB `Module`, `ObjectFile`, `Symtab`, `Symbol`, `CompileUnit`, `Function`, and plugin manager facilities. It does not use external debug parsers or type systems.

## Integration points
Used through the symbol-file plugin manager as a low-fidelity provider. It can resolve `eSymbolContextSymbol` by finding a symbol containing a file address, and can populate LLDB functions from code symbols.

## Risks
Most symbol-file methods return empty or false, so callers must tolerate missing types, variables, line tables, support files, and blocks. Function parsing only handles the no-source-index path; the source-index case is effectively unimplemented. Size inference from sorted code symbols can be imprecise.

## Test/build signals
Tests should cover object files with code symbols but no debug info, source-file symbol compile-unit counting, address-to-symbol resolution, and absence of type/line/variable support. Build only requires core LLDB symbol APIs.
