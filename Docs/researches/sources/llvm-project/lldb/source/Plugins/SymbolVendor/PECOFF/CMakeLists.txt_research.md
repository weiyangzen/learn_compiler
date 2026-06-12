# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/PECOFF/CMakeLists.txt

## Purpose
Builds the PE/COFF symbol vendor plugin.

## Important APIs/data structures
Uses `add_lldb_library(lldbPluginSymbolVendorPECOFF PLUGIN ...)` with `SymbolVendorPECOFF.cpp`. Links `lldbCore`, `lldbHost`, `lldbSymbol`, and `lldbPluginObjectFilePECOFF`.

## Control flow
Included from the parent symbol-vendor CMake file and compiled as an LLDB plugin.

## Dependencies
Requires PE/COFF object-file plugin support for format identification, PDB path extraction, UUID access, and section information.

## Integration points
Produces plugin `PE-COFF`, which locates PDB or DWARF debug files for PE/COFF modules.

## Risks
Missing object-file plugin linkage would break the core format checks.

## Test/build signals
Build should produce the PECOFF vendor. Tests should cover PDB path lookup, module-directory fallback, GNU debuglink fallback, and DWARF section grafting.
