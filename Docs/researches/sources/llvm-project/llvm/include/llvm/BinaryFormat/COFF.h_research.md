# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/COFF.h

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/COFF.h`
- Purpose: broad constant/structure catalog for COFF/PE/Win32 binary formats used across LLVM object, linker, and toolchain code.
- Important symbols: file/header structs (`header`, `BigObjHeader`, `DOSHeader`, `PE32Header`, `DataDirectory`), symbol/section/relocation structs, machine/characteristic/relocation enums, import-related structs, `GuardFlags`, `Feat00Flags`, and helpers like `isArm64EC`, `isAnyArm64`, `is64Bit`, `isReservedSectionNumber`, `encodeSectionName`.
- Dependencies: only low-level support headers and integer types; designed as a lightweight binary-layout definition header.
- Integration role: shared source of truth for COFF field layouts and numeric constants; many of these structs are wire-format representations and therefore ABI-sensitive.
- Risks: layout correctness is critical. The header uses raw POD structs without packing annotations here, so it relies on field ordering/types matching the spec exactly. Consumers must also handle endian and file-bounds validation elsewhere.
- Study notes: this file is split between object-file COFF and full PE image metadata. The helper methods on import-table entries are small but reveal intended field interpretation patterns.
