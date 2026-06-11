# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiAsmBackend.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiAsmBackend.cpp`
Purpose: assembler backend for fixup application, nop emission, and object-writer creation. Important symbols: `adjustFixupValue`, `LanaiAsmBackend::applyFixup`, `getFixupKindInfo`, `writeNopData`, `createObjectTargetWriter`. Dependencies/integration: cooperates with fixup enums, ELF object writer, and big-endian instruction layout. Risks/study notes: fixups are applied with simple OR-masking into loaded instruction bytes; comments admit `21`-bit relocations are cosmetically modeled as 16-bit regions, so tooling assumptions around bit ranges are non-obvious.
