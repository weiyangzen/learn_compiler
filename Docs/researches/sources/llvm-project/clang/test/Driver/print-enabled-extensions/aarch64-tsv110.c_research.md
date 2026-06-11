# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-tsv110.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-tsv110.c`
Purpose: verifies the enabled extensions for `-mcpu=tsv110`. Important rows include `DPB`, `DotProd`, `FCMA`, `FHM`, `FP16`, `PAN2`, `RAS`, `SPE`, `UAO`, and `VHE`, representing a moderate Armv8.2/v8.3 profile. Integration role: regression coverage for a mid-generation AArch64 CPU preset. Risk/study note: the combination of FP16/FHM and virtualization/system features is the salient study pattern.
