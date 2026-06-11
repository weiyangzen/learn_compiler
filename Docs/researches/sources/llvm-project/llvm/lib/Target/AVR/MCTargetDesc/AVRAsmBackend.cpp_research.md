# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRAsmBackend.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRAsmBackend.cpp`
Purpose: implements AVR fixup adjustment, relocation forcing, fixup metadata, and NOP data emission.
Important symbols/configuration: `adjust::*` helpers for branch/call/immediate/port/LDS-STS fixups; `adjustFixupValue()` central dispatch; `applyFixup()` records relocations when needed and writes bitfields; `getFixupKind()` maps textual reloc names; `getFixupKindInfo()` defines sizes/offsets for every target fixup; `forceRelocation()` always relocates branch/call fixups.
Dependencies: `AVRFixupKinds`, ELF relocation defs, MC assembler/object writer APIs.
Integration role: turns symbolic fixups into either encoded bits or emitted relocations in object files.
Risks: many AVR fixups target non-contiguous bits; comments note workaround by pretending some cover full instruction width. Any enum/table ordering mismatch with `AVRFixupKinds.h` is a hard correctness bug.
Study notes: this is the core ABI/object-format logic for AVR relocations.
