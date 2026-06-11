# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ExpandVectorPredication.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ExpandVectorPredication.h`
- Purpose: declares utility API for expanding VP intrinsics.
- Important symbols: `VPExpansionDetails` reports whether an intrinsic was unchanged, operand-updated, or fully replaced; `expandVectorPredicationIntrinsic(VPIntrinsic &, const TargetTransformInfo &)` is the single entrypoint.
- Dependencies/integration: depends on `VPIntrinsic` and `TargetTransformInfo`; likely used by vector predication lowering/legalization paths.
- Risks/study notes: explicit tri-state result suggests callers may need different cleanup/update handling depending on rewrite depth.
