# Research: sources/llvm-project/lldb/source/Symbol/SymbolVendor.cpp

## Purpose
`SymbolVendor.cpp` selects and owns a module's symbol-file representation. It allows platform plugins to supply custom vendors, and otherwise falls back to constructing a basic `SymbolVendor` around either a separate symbol file object or the module's main object file.

## Important APIs/Data Structures
- `SymbolVendor::FindPlugin` iterates `PluginManager::GetSymbolVendorCreateCallbacks()`.
- Fallback lookup uses `module_sp->GetSymbolFileFileSpec()` and `ObjectFile::FindPlugin`.
- `SymbolVendor` inherits `ModuleChild` and owns `m_sym_file_up`.
- `AddSymbolFileRepresentation` installs the `SymbolFile` chosen for an object file.

## Control Flow
Plugin vendor callbacks are tried first and the first non-null vendor wins. If no vendor plugin handles the module, the fallback checks whether the module specifies a separate symbol-file path different from the main object file. When present, it creates an object file for that path. Otherwise it reuses the module's main object file. A default vendor is created and `AddSymbolFileRepresentation` calls `SymbolFile::FindPlugin` under the module mutex.

## Dependencies
The file depends on `Module`, `PluginManager`, `CompileUnit`, `ObjectFile`, `SymbolFile`, `Stream`, `FileSystem`, and `DataExtractor`.

## Integration Points
Modules call into symbol vendors to access debug information. Platform-specific symbol discovery can replace the default path by registering symbol-vendor callbacks. The default path integrates with `ObjectFile` plugin discovery and then `SymbolFile` plugin discovery.

## Risks
- The first vendor plugin to return a value wins; callback ordering matters.
- If a separate symbol file path is invalid or unrecognized, fallback silently uses the main object file.
- `AddSymbolFileRepresentation` replaces `m_sym_file_up`; multiple representations are not accumulated here.
- The module mutex is held while selecting the symbol file, so plugin callbacks must avoid lock cycles.

## Test/Build Signals
Tests should cover custom vendor callback precedence, separate symbol-file object creation, fallback to main object file, replacement behavior in `AddSymbolFileRepresentation`, and module-lock expectations during symbol-file selection.
