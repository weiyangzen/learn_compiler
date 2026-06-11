# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiFixupKinds.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiFixupKinds.h`
Purpose: canonical enumeration of Lanai target fixups. Important symbols: `FIXUP_LANAI_NONE`, `21`, `21_F`, `25`, `32`, `HI16`, `LO16`, and `NumTargetFixupKinds`. Dependencies/integration: consumed by assembler backend, code emitter, and ELF object writer; ordering must match the fixup-info table in `LanaiAsmBackend.cpp`. Risks/study notes: comment has a typo (“save order”) but the ordering requirement is critical.
