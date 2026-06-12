# Research: sources/llvm-project/lld/MachO/Dwarf.h

## Purpose
Declares `DwarfObject`, the adapter between Mach-O input debug sections and LLVM's DWARF parsing utilities. LLD uses it to read enough debug info for source paths and line numbers without emitting full DWARF itself.

## Important APIs and Data Structures
`DwarfObject` derives from `llvm::DWARFObject`. It overrides `isLittleEndian()`, `find()`, `forEachInfoSections()`, `getAbbrevSection()`, `getStrSection()`, `getLineSection()`, and `getStrOffsetsSection()`. It stores `DWARFSection` members for info, line, and string offsets plus `StringRef` storage for abbrev and string sections. `create(ObjFile *)` is the factory.

## Control Flow
The header exposes a minimal DWARF object: callers receive one info section through `forEachInfoSections()`, direct references for line and string-offset sections, and no relocation lookup because `find()` is a TODO returning `std::nullopt`.

## Dependencies
Includes LLVM `StringRef` and `DWARFObject`. It forward-declares `ObjFile`. The implementation depends on Mach-O debug input sections and section-name constants.

## Integration Points
Object-file parsing or diagnostics can create `DwarfObject` for a Mach-O object when debug sections are present. LLVM DWARF consumers then operate through the standard `DWARFObject` interface.

## Risks
Relocation lookup is unimplemented, so any DWARF consumer needing relocated debug references may get incomplete data. The class assumes little-endian Mach-O targets. It exposes only selected sections, matching LLD's current STABS-oriented debug-info strategy.

## Test and Build Signals
Signals include successful compilation against LLVM DWARF APIs and tests that need source file and line extraction from Mach-O DWARF. Missing relocated-DWARF support should be visible in tests involving debug-info references that require relocation.
