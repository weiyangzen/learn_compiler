# Research: sources/llvm-project/llvm/include/llvm/TargetParser/AArch64CPUFeatures.inc

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/AArch64CPUFeatures.inc`
- Purpose: shared enum for AArch64 function multiversioning/runtime CPU feature bits, intentionally duplicated between LLVM and compiler-rt.
- Important symbols: `enum CPUFeatures` with ordered feature indices, reserved legacy slots, `FEAT_MAX`, `FEAT_EXT`, and `FEAT_INIT`.
- Dependencies: included directly into `AArch64TargetParser.h`; comments indicate compiler-rt runtime consumers depend on exact sync.
- Integration role: provides stable bit positions for FMV/runtime host feature checks rather than ad hoc strings.
- Risks/study notes: ordering is ABI-sensitive. Reserved entries preserve legacy numbering, so removal/reordering would break external consumers. `FEAT_EXT` and `FEAT_INIT` are protocol-like markers, not ordinary features.
