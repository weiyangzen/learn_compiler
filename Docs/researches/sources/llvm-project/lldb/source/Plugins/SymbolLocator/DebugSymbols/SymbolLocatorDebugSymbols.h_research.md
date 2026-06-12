# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/DebugSymbols/SymbolLocatorDebugSymbols.h

## Purpose
Declares the Darwin DebugSymbols symbol locator plugin interface.

## Important APIs/data structures
`SymbolLocatorDebugSymbols` derives from `SymbolLocator` and declares plugin lifecycle, `CreateInstance`, executable lookup, symbol-file lookup, object/symbol download, and `FindSymbolFileInBundle`.

## Control flow
The class exposes static callbacks rather than instance state. `Initialize` registers those callbacks with the plugin manager; runtime lookup uses `ModuleSpec`, `FileSpecList`, UUID, and architecture inputs.

## Dependencies
Includes LLDB `SymbolLocator` and private forward declarations. Implementation supplies the macOS-specific dependencies.

## Integration points
The callbacks are consumed by `PluginManager` and symbol vendors looking for dSYM bundles or matching object files on Darwin.

## Risks
Static callback signatures must remain aligned with `PluginManager::RegisterPlugin`. The plugin name uses `DebugSymbols`, matching the macOS framework concept rather than a generic lowercase name.

## Test/build signals
Compilation catches callback signature drift. Tests should verify that dSYM bundle lookup returns a file matching UUID and architecture.
