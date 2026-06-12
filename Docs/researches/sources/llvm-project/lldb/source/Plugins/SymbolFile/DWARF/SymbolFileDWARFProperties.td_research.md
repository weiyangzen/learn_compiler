# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileDWARFProperties.td

## Purpose
`SymbolFileDWARFProperties.td` declares LLDB settings for the DWARF symbol-file plugin. The file currently defines one global property that controls whether object-file DWARF indexes are trusted.

## Important APIs/data structures
The TableGen definition imports `PropertiesBase.td` and defines settings under `Definition = "symbolfiledwarf"` and `Path = "plugin.symbol-file.dwarf"`. The `IgnoreIndexes` property maps to the user setting `ignore-file-indexes`, has Boolean type, is global, defaults to false, and is described as forcing LLDB to ignore object-file indexes and manually index DWARF.

## Control flow
This file is consumed by LLDB's TableGen property-generation pipeline. At build time it produces property accessors/metadata. At runtime, the DWARF symbol-file implementation can read the generated setting to decide whether to use existing DWARF accelerator/index data or build its own indexes.

## Dependencies
The file depends on LLDB's core property TableGen definitions in `include/lldb/Core/PropertiesBase.td`. It does not include C++ code directly.

## Integration points
The setting integrates with LLDB's `settings set plugin.symbol-file.dwarf.ignore-file-indexes` user surface and with DWARF indexing code that decides between on-disk indexes and manual indexing.

## Risks
Because the setting is global, changing it affects all DWARF symbol files in a debugging session. Ignoring indexes can avoid bad or stale indexes but may increase indexing cost substantially. Trusting indexes by default requires good validation in the consuming code.

## Test/build signals
Build signals include successful TableGen generation for LLDB properties. Runtime signals include checking that the setting appears under `plugin.symbol-file.dwarf`, defaults to false, can be toggled, and changes whether DWARF indexing uses file indexes.
