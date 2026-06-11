# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Sparc.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/Sparc.def`
Purpose: SPARC relocation registry.

Important symbols/configuration: classic width/disp/HI22/LO10 relocations, PLT/GOT families, 64-bit forms, TLS families, GOTDATA operations, size relocations, and `IRELATIVE`.

Dependencies: only `ELF_RELOC`.

Integration role: enum source for SPARC ELF support.

Risks: many similarly named split relocations (`HH22`, `HM10`, `LM22`, `HIX22`, `LOX10`) require careful arithmetic handling elsewhere.

Study notes: the file shows how SPARC address construction uses multiple staged relocations.
