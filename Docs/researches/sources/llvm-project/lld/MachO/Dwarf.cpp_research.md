# Research: sources/llvm-project/lld/MachO/Dwarf.cpp

## Purpose
Builds `DwarfObject` instances from Mach-O `ObjFile` debug sections. The implementation intentionally captures only the DWARF sections needed for LLD's source-path and line-number extraction.

## Important APIs and Data Structures
The only implemented function is `DwarfObject::create(ObjFile *)`. It fills `infoSection.Data`, `lineSection.Data`, `strOffsSection.Data`, `abbrevSection`, and `strSection` by matching section names with `StringSwitch`.

## Control Flow
`create()` allocates a `DwarfObject`, iterates `obj->debugSections`, maps known debug section names to member storage, copies section data as `StringRef`s, and sets `hasDwarfInfo` when any relevant section is found. It returns the object if at least one relevant section exists, otherwise `nullptr`.

## Dependencies
Depends on `Dwarf.h`, `InputFiles.h`, `InputSection.h`, `OutputSegment.h`, LLVM `StringSwitch`, and Mach-O section-name constants such as `debugInfo`, `debugLine`, `debugStrOffs`, `debugAbbrev`, and `debugStr`.

## Integration Points
This factory is used by Mach-O object/debug processing that needs a `DWARFObject` adapter. It cooperates with the broader linker choice to emit object-file paths in STABS rather than copying full DWARF to output.

## Risks
`hasDwarfInfo` is true if any one recognized section exists, even if the set is incomplete for the eventual DWARF consumer. Section data is referenced rather than owned, so object/input-section lifetime must outlive the `DwarfObject`. Relocations are not populated because `DwarfObject::find()` is unimplemented in the header.

## Test and Build Signals
Build signals come from `lldMachO`. Runtime tests should include object files with complete and partial DWARF debug sections, source-line diagnostics, and cases with no relevant DWARF sections returning `nullptr`.
