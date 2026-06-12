# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/PECOFF/SymbolVendorPECOFF.cpp

## Purpose
Implements the PE/COFF symbol vendor. It locates external symbol files such as PDBs or DWARF debug files for PE/COFF modules and attaches them as debug-info object-file representations.

## Important APIs/data structures
`SymbolVendorPECOFF` registers as plugin `PE-COFF`. `CreateInstance` uses `ObjectFilePECOFF`, module UUIDs, optional PDB path, optional `.gnu_debuglink`, `Target::GetDefaultDebugFileSearchPaths`, `PluginManager::LocateExecutableSymbolFile`, and `ObjectFile::FindPlugin`.

## Control flow
Creation exits unless the module has a PE/COFF object file, a UUID, and no embedded DWARF debug info. It honors explicit module symbol-file specs; otherwise it prefers the CodeView PDB path and prepends the executable directory to search paths, then tries debuglink. If a located file opens as an object file, it is marked debug info. Any DWARF sections found in that object are copied into the module section list, then the debug object is added to the vendor.

## Dependencies
Depends on the PECOFF object-file plugin, LLDB module/object/section APIs, symbol locators, target search paths, host filesystem, and timer utilities.

## Integration points
Bridges PE/COFF modules to PDB or external DWARF symbol files. It supplies the object representation that downstream symbol-file plugins parse.

## Risks
The vendor returns null when embedded DWARF exists, so external PDB discovery may not happen in mixed cases. UUID is required. DWARF section grafting covers a fixed list and may need updates as LLDB supports new DWARF sections.

## Test/build signals
Tests should cover CodeView PDB path use, explicit symbol files, directory fallback, SymStore/default locator interaction, missing UUID, embedded debug early exit, and external DWARF section import.
