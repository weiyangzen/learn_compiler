# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiTargetTransformInfo.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiTargetTransformInfo.h`
Purpose: Lanai-specific TTI cost model. Important symbols: `shouldBuildLookupTables`, `getPopcntSupport`, `getIntImmCost*`, and `getArithmeticInstrCost`. Dependencies/integration: used by IR optimizers through `TargetTransformInfo`; consults `LanaiSubtarget` and `LanaiTargetLowering`. Risks/study notes: cost model is deliberately simple and heavily penalizes mul/div/rem to discourage software-emulated ops; immediate cost rules are keyed to Lanai’s 16/21/32-bit materialization forms.
