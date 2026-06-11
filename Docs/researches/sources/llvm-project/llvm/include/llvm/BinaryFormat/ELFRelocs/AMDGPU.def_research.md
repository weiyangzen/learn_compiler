# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/AMDGPU.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/ELFRelocs/AMDGPU.def`
Purpose: minimal X-macro relocation list for AMDGPU ELF objects.

Important symbols/configuration: mostly absolute/relative relocations such as `R_AMDGPU_ABS32_LO`, `ABS32_HI`, `ABS64`, `REL32`, `REL64`, GOT PC-relative forms, and `RELATIVE64`.

Dependencies: only `ELF_RELOC`.

Integration role: feeds `ELF.h`’s AMDGPU relocation enum.

Risks: the list is short and architecture-specific, so missing future codes is a likely spec-drift point; low/high split relocations need consumers to interpret paired semantics correctly.

Study notes: compared with CPU targets, AMDGPU reloc coverage here is compact and oriented toward code object relocation rather than a large legacy ABI surface.
