# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/CSKY.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/CSKY.def`
Purpose: C-SKY relocation registry.

Important symbols/configuration: PC-relative immediate forms, dynamic/GOT/PLT relocations, high/low 16-bit splits, data/thread-local offsets, callgraph/`IRELATIVE`, and vector/loop-specific immediate relocations.

Dependencies: only `ELF_RELOC`.

Integration role: enum generation for C-SKY ELF handling.

Risks: many names differ only by bit-width or addressing-mode suffixes, increasing table-maintenance and consumer-decoding risk.

Study notes: the file reflects instruction-field-specific relocations more than generic address-class relocations.
