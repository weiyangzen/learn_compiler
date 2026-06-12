# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/JSON/SymbolFileJSON.cpp

## Purpose
`SymbolFileJSON.cpp` implements a minimal LLDB symbol-file plugin that reads function/global symbol information from JSON object files. It does not parse source-level compile units, line tables, types, blocks, or variables.

## Important APIs/data structures
The plugin is defined with `LLDB_PLUGIN_DEFINE(SymbolFileJSON)`. Key methods are `Initialize`, `Terminate`, `GetPluginDescriptionStatic`, `CreateInstance`, `CalculateAbilities`, `ResolveSymbolContext`, `ParseCompileUnitAtIndex`, `GetTypes`, and `AddSymbols`.

`CalculateAbilities` returns `GlobalVariables | Functions` only when the object file is an `ObjectFileJSON`. `ResolveSymbolContext` resolves only `eSymbolContextSymbol` by looking up a symbol containing the requested file address in the object file's `Symtab`.

## Control flow
Plugin initialization registers the plugin name and factory with `PluginManager`; termination unregisters it. Instance creation wraps the object file in `SymbolFileJSON`. Symbol context resolution locks the module mutex, verifies a symtab exists, and conditionally fills `sc.symbol`. `AddSymbols` merges the JSON object file's symtab into a destination symtab unless it is already the same object.

## Dependencies
The implementation depends on `SymbolFileJSON.h`, `ObjectFileJSON`, LLDB `PluginManager`, `Module`, `ObjectFile`, `Symtab`, `Symbol`, `SymbolContext`, `TypeList`, logging/timer utilities, and LLVM memory-buffer support.

## Integration points
It integrates with `Plugins/ObjectFile/JSON/ObjectFileJSON`, LLDB's symbol-file plugin registry, and symtab merging through `SymbolFile::AddSymbols`. It exposes function/global symbol ability bits so target symbol resolution can use JSON-provided symbols.

## Risks
Most symbol-file operations are intentionally stubbed, so users should not expect source lines, types, variables, compile units, or language information. `AddSymbols` blindly copies all JSON symtab entries and finalizes the destination, so duplicate handling depends on `Symtab` behavior.

## Test/build signals
Tests should load a JSON object file, verify the plugin advertises function/global-variable abilities, resolve a symbol by address, and confirm symbols are merged into a module symtab. Negative tests should confirm non-JSON object files yield zero abilities.
