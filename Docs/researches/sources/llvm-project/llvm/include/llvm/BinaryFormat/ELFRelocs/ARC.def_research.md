# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/ARC.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/ARC.def`
Purpose: ARC relocation code registry.

Important symbols/configuration: basic width relocations, PC-relative branch forms, SDA/small-data relocations, GOT/PLT/dynamic entries, TLS relocations, and `_ME` variants.

Dependencies: only `ELF_RELOC`.

Integration role: provides ARC relocation enums to ELF consumers.

Risks: many similar names with suffix variations (`_1`, `_2`, `_ME`, `_PLT`) are easy to mis-handle; numbering is sparse and non-monotonic in places.

Study notes: this file shows how deeply some targets encode addressing modes and instruction forms into relocation naming.
