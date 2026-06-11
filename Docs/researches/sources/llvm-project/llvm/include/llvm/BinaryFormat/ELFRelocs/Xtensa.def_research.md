# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Xtensa.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Xtensa.def`
Purpose: Xtensa relocation registry.

Important symbols/configuration: runtime/dynamic relocations, assembler transform relocations (`ASM_EXPAND`, `ASM_SIMPLIFY`), many `SLOT*_OP` and `SLOT*_ALT` encodings, diff relocations, and TLS descriptor/TLS call forms.

Dependencies: only `ELF_RELOC`.

Integration role: provides Xtensa relocation enums.

Risks: many relocations are assembler or instruction-slot specific, so generic relocation handling abstractions may be too weak.

Study notes: this table is notable for exposing Xtensa’s instruction-slot machinery directly in relocation names.
