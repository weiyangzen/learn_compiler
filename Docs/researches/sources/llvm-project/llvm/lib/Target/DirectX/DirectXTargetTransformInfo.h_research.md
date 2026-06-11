# Research: sources/llvm-project/llvm/lib/Target/DirectX/DirectXTargetTransformInfo.h

Source group: `group-006500-519a0f17120d`
Grouped report: `Docs/researches/groups/group-006500-519a0f17120d_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DirectXTargetTransformInfo.h`
Purpose: declares DirectX TTI implementation. Important symbols: `DirectXTTIImpl`, stored `ST`/`TLI`, minimum vector register width `32`, intrinsic query overrides, and `getPartialReductionCost()` returning invalid cost. Dependencies: `BasicTTIImpl`, target machine/subtarget headers. Integration role: target-specific performance/semantic model for optimizer queries. Risks/study notes: invalid partial-reduction cost effectively declines support for that cost model path.
