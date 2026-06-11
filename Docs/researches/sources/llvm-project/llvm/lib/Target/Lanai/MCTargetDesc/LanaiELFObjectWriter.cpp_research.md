# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiELFObjectWriter.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiELFObjectWriter.cpp`
Purpose: maps MC fixups to ELF relocation types. Important symbols: `LanaiELFObjectWriter`, `getRelocType`, `needsRelocateWithSymbol`, `createLanaiELFObjectWriter`. Dependencies/integration: paired with `LanaiAsmBackend` and `LanaiFixupKinds`; emits ELF relocations with addends for `EM_LANAI`. Risks/study notes: `needsRelocateWithSymbol` is true for most symbolic relocations except LO16/NONE, which affects relocation expression shaping and linker expectations.
