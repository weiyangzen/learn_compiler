# Research: sources/llvm-project/lld/ELF/DWARF.cpp

## Purpose

This file adapts lld ELF input sections to LLVM’s `DWARFObject` interface, primarily for features such as `--gdb-index` and DWARF-based diagnostics. It collects debug sections from an object file and supplies relocation lookup/resolution for DWARF consumers.

## Important APIs/data structures

The implemented template class is `LLDDwarfObj<ELFT>`, declared in `DWARF.h`. Its constructor extracts debug sections from an `ObjFile<ELFT>`. `find` locates relocations at a given offset in a DWARF section, and `findAux` handles either REL or RELA arrays.

`LLDRelocationResolver<RelTy>` provides a resolver callback for LLVM `RelocAddrEntry`. The primary template treats RELA-style relocation values as symbol value plus explicit addend. The `Elf_Rel_Impl` specialization treats REL-style relocation values as symbol value plus location data.

## Control flow

The constructor iterates the object’s lld input sections and matching ELF section headers. Named DWARF sections such as `.debug_addr`, `.debug_line`, `.debug_loclists`, `.debug_names`, `.debug_ranges`, `.debug_rnglists`, and `.debug_str_offsets` are stored as `LLDDWARFSection`s with decompressed data and a back-pointer to the input section. String-like sections such as `.debug_abbrev`, `.debug_str`, and `.debug_line_str` are stored as `StringRef`s.

For `.debug_info`, the constructor ignores sections whose original ELF section header has `SHF_GROUP`, because DWARF v5 type units in COMDAT groups are not compile units and should not drive `.gdb_index` or diagnostics.

`find` retrieves the section’s relocations without CREL support and dispatches to `findAux` for REL or RELA. `findAux` uses `partition_point` to find a relocation with exact offset, resolves the symbol and section index from the owning object file, tolerates undefined symbols that may refer to discarded sections, and returns a `RelocAddrEntry` with a resolver callback.

## Dependencies

The file depends on `DWARF.h`, `InputSection.h`, `Symbols.h`, LLVM object and DWARF types, and lld helper functions such as `getAddend`, `getRelocTargetSym`, and section decompression.

## Integration points

`LLDDwarfObj` is instantiated for all four ELF class/endian combinations. Consumers in lld can pass it to LLVM DWARF parsing code while preserving lld’s input-section model and relocation resolution. It bridges lld’s `ObjFile`/`InputSectionBase` world to LLVM’s `DWARFObject` and `RelocAddrEntry` expectations.

## Risks

The `.debug_info` COMDAT filtering is heuristic and could need refinement if compile units are placed in COMDAT groups in the future. Relocation lookup assumes relocations are ordered by offset for `partition_point`. Undefined-symbol handling is intentionally permissive for discarded-section debug references; changing it could truncate debug range decoding. CREL is explicitly not supported in this lookup path.

## Test/build signals

This source is built into `lldELF`. Useful tests include `--gdb-index`, DWARF diagnostics with relocated ranges, compressed debug sections, DWARF v5 type-unit filtering, REL and RELA object coverage, and all ELF class/endian template instantiations.
