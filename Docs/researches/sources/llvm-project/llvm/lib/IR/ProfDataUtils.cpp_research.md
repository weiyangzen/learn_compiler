# Research: sources/llvm-project/llvm/lib/IR/ProfDataUtils.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/ProfDataUtils.cpp`
Purpose: utility layer for `MD_prof` metadata creation, recognition, extraction, scaling, and unknown-profile markers. Important symbols/configuration: `MDProfLabels`, `ElideAllZeroBranchWeights`, `isBranchWeightMD`, `getBranchWeightOffset`, `extractProfTotalWeight`, `setBranchWeights`, `scaleProfData`, and `applyProfMetadataIfEnabled`; gated partly by `ProfcheckDisableMetadataFixes`.
Dependencies/integration: consumed by instruction/profile passes and by metadata merging code in `Metadata.cpp`; uses `MDBuilder`, `ConstantInt`, and `Function` entry-count metadata. Risks/study notes: metadata layout is string-tagged rather than enum-tagged, so operand conventions are critical; count-scaling uses wide `APInt` math to avoid overflow but only for supported metadata shapes.
