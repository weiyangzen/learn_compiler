# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/SystemZ.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/SystemZ.def`
Purpose: SystemZ/S390 relocation registry.

Important symbols/configuration: direct/PC/GOT/PLT forms across multiple widths, GOTPLT/PLTOFF variants, TLS families, 20-bit forms, and `IRELATIVE`.

Dependencies: only `ELF_RELOC`.

Integration role: source of zSeries relocation enum values.

Risks: width-specific and doubled-displacement (`DBL`) names imply instruction-format coupling that consumers must honor.

Study notes: this is a broad but regular table; TLS and GOT/PLT families are especially systematic.
