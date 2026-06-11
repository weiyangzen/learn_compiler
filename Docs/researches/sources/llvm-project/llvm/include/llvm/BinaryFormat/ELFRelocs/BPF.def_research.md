# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/BPF.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/BPF.def`
Purpose: very small BPF relocation list.

Important symbols/configuration: `R_BPF_64_64`, `ABS64`, `ABS32`, `NODYLD32`, and `R_BPF_64_32`.

Dependencies: only `ELF_RELOC`.

Integration role: enables LLVM BPF object readers/writers to name relocation types.

Risks: compactness means each code is semantically overloaded relative to the size of the table; consumers need target knowledge outside this file.

Study notes: unlike most targets, BPF has a tiny relocation vocabulary here.
