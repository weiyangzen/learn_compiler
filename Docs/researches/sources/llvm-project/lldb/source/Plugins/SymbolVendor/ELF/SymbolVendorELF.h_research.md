# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/ELF/SymbolVendorELF.h

## Purpose
Declares the ELF symbol vendor plugin class.

## Important APIs/data structures
`SymbolVendorELF` inherits `SymbolVendor`, defines plugin name `ELF`, and declares constructor, lifecycle, plugin description, and `CreateInstance` factory.

## Control flow
The plugin manager calls `CreateInstance` with a module. The implementation decides whether an ELF module needs an external debug representation.

## Dependencies
Includes LLDB `SymbolVendor` and private declarations. Implementation depends on ELF object-file support and symbol locators.

## Integration points
Registered in LLDB's symbol-vendor registry and selected for ELF modules.

## Risks
The class exposes no extra state or methods, so all format-specific behavior is concentrated in the factory. Constructor use should be limited to modules already validated as ELF.

## Test/build signals
Header changes should compile with `SymbolVendor` factory signatures. Runtime tests should confirm plugin name and factory selection for ELF modules.
