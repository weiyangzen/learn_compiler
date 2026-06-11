# Research: sources/llvm-project/llvm/lib/IR/ConstantFold.cpp

Source group: `group-006345-5b3b0ebe0370`
Grouped report: `Docs/researches/groups/group-006345-5b3b0ebe0370_research.md`

## `sources/llvm-project/llvm/lib/IR/ConstantFold.cpp`
- Purpose: implements IR-layer constant folding without target-dependent `DataLayout`, covering casts, selects, vector ops, aggregates, arithmetic, comparisons, and trivial GEP folding.
- Important symbols: `ConstantFoldCastInstruction()`, `FoldBitCast()`, `ConstantFoldSelectInstruction()`, `ConstantFoldExtractElementInstruction()`, `ConstantFoldInsertElementInstruction()`, `ConstantFoldShuffleVectorInstruction()`, `ConstantFoldUnaryInstruction()`, `ConstantFoldBinaryInstruction()`, `ConstantFoldCompareInstruction()`, `ConstantFoldGetElementPtr()`, plus helpers `foldConstantCastPair()` and `evaluateICmpRelation()`.
- Dependencies: uses core IR constants/types/operators, `PatternMatch`, `APInt`/`APSInt`, and some module/global inspection for pointer/global comparison folding and alignment-based `and` simplification.
- Integration role: backs `ConstantExpr::get*` creation and other IR simplifications. It is the target-independent front line before more powerful analysis-side constant folding.
- Risks: poison/undef rules are nontrivial and intentionally encoded per-op; changing them can alter IR semantics broadly. Some folds are deliberately refused without target data (`PPC_FP128`, pointer-int/address-space casts, many GEP cases). Vector handling distinguishes fixed vs scalable vectors and may bail out for scalable cases.
- Study notes: read with three themes in mind: poison/undef propagation policy, elementwise vector folding strategy, and pointer/global comparison heuristics. `evaluateICmpRelation()` is especially important for nontrivial pointer constant comparisons.
