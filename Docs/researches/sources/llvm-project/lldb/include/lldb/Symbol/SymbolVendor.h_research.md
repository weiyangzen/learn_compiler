# Research: sources/llvm-project/lldb/include/lldb/Symbol/SymbolVendor.h

## Purpose
`SymbolVendor.h` declares the abstraction responsible for finding and owning symbol-file representations for a module. Vendors can encapsulate platform-specific debug-info discovery such as dSYM files, debug maps, standalone debug files, or runtime data.

## Important APIs and Data Structures
`lldb_private::SymbolVendor` inherits `ModuleChild` and `PluginInterface`. It has static plugin discovery via `FindPlugin`, a constructor taking `ModuleSP`, `AddSymbolFileRepresentation(const ObjectFileSP &)`, `GetSymbolFile()`, and a default plugin name of `"vendor-default"`. It owns a `std::unique_ptr<SymbolFile> m_sym_file_up`; subclasses may maintain more symbol files.

## Control Flow
For a module, LLDB asks `FindPlugin` to select a vendor. The vendor then adds one or more object-file representations and creates the appropriate `SymbolFile` parser. Consumers retrieve the current symbol file through `GetSymbolFile`.

## Dependencies
The header depends on module/plugin infrastructure, `SourceModule`, `SymbolFile`, `TypeMap`, LLDB private declarations, and LLVM `DenseSet`.

## Integration Points
`SymbolVendor` sits between `Module` and `SymbolFile` selection. It coordinates object files containing debug info, platform-specific symbol lookup, and the module's primary debug-info parser.

## Risks
The base class only stores one symbol file, while comments allow subclasses to use multiple sources; callers using `GetSymbolFile` may not see subclass-specific aggregation unless overridden elsewhere. Plugin selection and feedback stream behavior are declared but not visible here. Ownership through `unique_ptr` means symbol-file lifetime is tied tightly to the vendor.

## Test/Build Signals
Tests should cover vendor plugin selection, default vendor behavior, adding separate symbol object files, symbol-file lifetime, and subclass behavior with multiple symbol sources. Build signals include successful construction from `ModuleSP` and plugin name compatibility.
