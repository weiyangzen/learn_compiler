# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/ELF/CMakeLists.txt

## Purpose
Builds the ELF symbol vendor plugin.

## Important APIs/data structures
Uses `add_lldb_library(lldbPluginSymbolVendorELF PLUGIN ...)` with `SymbolVendorELF.cpp`. Links `lldbCore`, `lldbHost`, `lldbSymbol`, and `lldbPluginObjectFileELF`.

## Control flow
The parent symbol-vendor CMake file includes this directory and applies symbol-vendor plugin properties.

## Dependencies
The object-file ELF plugin dependency is required because the implementation identifies and opens ELF object files and checks ELF-specific sections.

## Integration points
Produces a plugin named `ELF` that can locate external DWARF/debug files for ELF modules.

## Risks
Missing `lldbPluginObjectFileELF` linkage would break RTTI/class checks and object-file creation paths.

## Test/build signals
Build should produce the ELF vendor plugin. Tests should cover stripped ELF modules, `.gnu_debuglink`, build-id lookup, and DWP handling.
