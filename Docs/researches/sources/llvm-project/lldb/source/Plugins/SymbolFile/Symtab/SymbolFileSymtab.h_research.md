# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/Symtab/SymbolFileSymtab.h

## Purpose
Declares the `SymbolFileSymtab` plugin class, a lightweight `SymbolFileCommon` subclass that exposes object symbol table information through the symbol-file interface.

## Important APIs/data structures
The class overrides compile-unit, function, line-table, macro, support-file, type, import, block, variable, dynamic-array, completion, and address-resolution methods. It stores cached symbol indexes for source, function, code, and data symbols, plus an Objective-C class name index map.

## Control flow
The header defines a lazy parse contract: `CalculateAbilities` fills index caches, `CalculateNumCompileUnits` and `ParseCompileUnitAtIndex` use source symbol indexes, and `ParseFunctions` consumes cached function/code indexes.

## Dependencies
Includes LLDB `SymbolFile` and `Symtab` plus standard containers and `optional`. It inherits plugin lifecycle and RTTI conventions used by other LLDB plugins.

## Integration points
Registered under plugin name `symtab`, instantiated for an `ObjectFileSP`, and called by LLDB when symbol-table-only information is requested.

## Risks
The header advertises many overrides that the implementation intentionally stubs. Users may see limited debugging behavior even though the plugin reports some abilities.

## Test/build signals
Interface drift in `SymbolFile` will be caught by compilation. Behavioral tests should ensure unsupported parse methods fail cleanly and address resolution remains available.
