# Research: sources/llvm-project/lld/ELF/DWARF.h

## Purpose

This header declares lld’s ELF-backed implementation of LLVM’s `DWARFObject` interface. It lets lld expose input debug sections and relocation lookup to LLVM DWARF consumers without converting the entire object file to LLVM’s normal object abstraction.

## Important APIs/data structures

`LLDDWARFSection final : public llvm::DWARFSection` adds an `InputSectionBase *sec` pointer to LLVM’s section data container. This ties DWARF section bytes back to lld’s section and relocation metadata.

`template <class ELFT> class LLDDwarfObj final : public llvm::DWARFObject` provides the public DWARF object interface. It implements section accessors for info, addr, line, loclists, ranges, rnglists, string offsets, GNU pubnames/pubtypes, `.debug_names`, abbreviation strings, `.debug_str`, and `.debug_line_str`. It also exposes `getInfoSection`, `isLittleEndian`, and relocation lookup through `find`.

Private `findAux` is templated on relocation record type so the implementation can handle REL and RELA uniformly.

## Control flow

The constructor and relocation lookup are implemented in `DWARF.cpp`. Users construct `LLDDwarfObj<ELFT>` from an `ObjFile<ELFT>`, then LLVM DWARF code calls the virtual accessors to read section data and calls `find` when it needs relocation information at a section offset.

`forEachInfoSections` currently reports the single selected `.debug_info` section. `getInfoSection` casts the stored section pointer back to `InputSection`, which assumes the constructor only assigns regular input sections for `.debug_info`.

## Dependencies

The header includes lld `InputFiles.h` and `InputSection.h`, LLVM DWARF context support, LLVM object ELF support, STL helper utilities, functional extras, and `<optional>`.

## Integration points

The type is used by lld features that parse DWARF from input object files, notably `.gdb_index` generation and diagnostics that need debug location information. It is instantiated for ELF32/ELF64 and little-/big-endian variants in `DWARF.cpp`.

## Risks

The object presents a narrowed DWARF view: file name is empty, only one info section is iterated, and section availability depends on names recognized by the constructor. `getInfoSection` assumes the info section pointer is valid and regular. Adding new DWARF sections requires updates to both the header’s stored members/accessors and the constructor’s section-name switch.

## Test/build signals

Build coverage comes from `DWARF.cpp` template instantiations and DWARF-consuming lld sources. Functional tests should cover `.gdb_index`, `.debug_names`/GNU pub sections, missing optional debug sections, endian handling, and relocation lookup through both REL and RELA debug sections.
