# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/JSON/SymbolFileJSON.h

## Purpose
`SymbolFileJSON.h` declares the JSON symbol-file plugin. It provides a narrow `SymbolFileCommon` implementation focused on symbols from JSON object files while stubbing source-level debug-information features.

## Important APIs/data structures
`SymbolFileJSON` derives from `SymbolFileCommon` and implements LLVM RTTI. It declares plugin lifecycle functions, `GetPluginNameStatic`, `GetPluginDescriptionStatic`, `CreateInstance`, `GetPluginName`, `CalculateAbilities`, `ResolveSymbolContext`, `ParseCompileUnitAtIndex`, `GetTypes`, and `AddSymbols`.

Most parse methods return defaults: unknown language, zero functions/types/blocks/variables, false for line tables/macros/support files/imported modules, zero compile units, null type resolution, no dynamic array info, and false type completion. A private `m_symbols` vector and `GetBaseFileAddress` are declared, though the implementation currently operates through the object-file symtab.

## Control flow
The plugin enters through LLDB plugin creation, advertises abilities based on object-file type, and serves symbol-only queries. Unsupported higher-level debug-info requests immediately return empty results.

## Dependencies
The header depends on LLDB `CompileUnit`, `SymbolFile`, object-file smart pointers, `SupportFileList`, `CompilerType`, `Address`, `SymbolContext`, `TypeList`, and C++ standard containers.

## Integration points
It integrates with `ObjectFileJSON`, the LLDB plugin manager, and the generic `SymbolFile` interface. Its intentionally sparse overrides let LLDB ask normal symbol-file questions without crashing while receiving empty answers for unsupported features.

## Risks
The class name says symbol file, but the implemented behavior is symtab-oriented. Any caller assuming compile units or type information from `CalculateAbilities` would be wrong; the ability flags must remain aligned with actual support.

## Test/build signals
Build signals are successful plugin target compilation. Runtime tests should validate symbol-only behavior, default returns for unsupported parse APIs, and safe operation when no symtab is present.
