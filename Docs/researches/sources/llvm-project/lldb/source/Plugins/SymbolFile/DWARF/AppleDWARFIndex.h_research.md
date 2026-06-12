# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/AppleDWARFIndex.h

## Purpose
Declares the DWARF index implementation backed by Apple accelerator tables.

## Important APIs/data structures
`AppleDWARFIndex` derives from `DWARFIndex`. It exposes static `Create`, an owning constructor for four accelerator tables and their backing buffers, no-op `Preload`, lookup overrides for globals, Objective-C methods/classes, types, namespaces, and functions, and `Dump`. Private members hold `std::unique_ptr<llvm::AppleAcceleratorTable>` for names, namespaces, types, and Objective-C entries, plus `DataBufferSP` storage to keep table data alive.

## Control flow
The header establishes that lookups are callback-driven and can stop early through `IterationAction`. The private `SearchFor` helper centralizes named table scans with optional DWARF tag and qualified-name-hash filters.

## Dependencies
The declaration depends on `DWARFIndex`, LLDB private enumerations, and LLVM `DWARFAcceleratorTable`. It also uses `DWARFDataExtractor`, `DWARFDIE`, `DWARFDeclContext`, `SymbolFileDWARF`, `CompilerDeclContext`, `ConstString`, and `RegularExpression` through inherited interfaces or forward declarations.

## Integration points
The class plugs into the DWARF symbol-file indexing layer as one concrete `DWARFIndex`. Its storage members are an important integration detail because LLVM accelerator tables reference external section data.

## Risks
The class performs no preload work, so all costs occur during lookup. Query quality depends entirely on accelerator table availability and atom contents. Null table pointers are valid and must be handled by each lookup method.

## Test/build signals
Compilation validates all `DWARFIndex` overrides. Runtime signals include `Create` returning null for absent/invalid tables and lookup callbacks receiving DIEs when corresponding `.apple_*` sections are present.
