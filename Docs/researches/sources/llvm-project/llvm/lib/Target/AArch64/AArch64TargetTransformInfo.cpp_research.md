# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.cpp/chunk-7ca729e0bf5e-00001-of-00002_research.md` |
| 2 | 262144-298079 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.cpp/chunk-7ca729e0bf5e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7ca729e0bf5e-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.cpp`

Partial view of AArch64’s LLVM TargetTransformInfo implementation. This chunk defines many target-specific cost-model decisions, InstCombine hooks, SVE/SME intrinsic simplifications, vector/memory operation costs, reduction costs, and loop unrolling heuristics used by mid-end optimizations before AArch64 code generation.

Important configuration is exposed through hidden `cl::opt`s: SVE tail-folding controls, gather/scatter overheads, tail-folding thresholds, NEON non-constant stride overhead, SME streaming-mode call penalties, Falkor unroll workaround, DMB lookahead, and forced small-loop unroll threshold. `TailFoldingOption` parses `-sve-tail-folding=` values such as `disabled`, `default`, `simple`, `all`, plus flags for reductions, recurrences, and reverse predicates.

Important symbols include `AArch64TTIImpl::areInlineCompatible`, `areTypesABICompatible`, `getInlineCallPenalty`, `getIntImmCost*`, `getIntrinsicInstrCost`, `instCombineIntrinsic`, `getCastInstrCost`, `getArithmeticInstrCost`, `getCmpSelInstrCost`, memory intrinsic cost methods, reduction cost methods, and unrolling preference logic. The SME-aware inlining path uses `SMEAttrs`/`SMECallAttrs` to reject unsafe inlining across streaming mode, ZA/ZT0 state, or incompatible calls/intrinsics. Function multiversioning helpers read `fmv-features` versus `target-features` and query AArch64 feature/priority masks.

The SVE intrinsic combine machinery is a major local subsystem. `SVEIntrinsicInfo` describes predicate operand index, inactive-lane semantics, matching undef intrinsics, and equivalent IR opcodes. `constructSVEIntrinsicInfo` maps many `llvm.aarch64.sve.*` intrinsics into that model. Combines simplify all-active/no-active predicates, rewrite SVE arithmetic to normal IR where valid, eliminate redundant `svbool` conversions, canonicalize `ptest`, fold `dup`, `sel`, `last`, `cnt*`, `ptrue`, gather/scatter/index forms, and fuse multiply-add/sub patterns into SVE MLA/FMLA/MLS/FMLS intrinsics.

Dependencies are LLVM mid-end and backend APIs: `TargetTransformInfo`, `BasicTTIImpl`, `TargetLowering`, `CostTable`, `InstCombiner`, `LoopInfo`, `ScalarEvolution`, vectorization legality descriptors, AArch64 subtarget/lowering/addressing helpers, AArch64 intrinsic IDs, and SVE/SME attribute utilities. It integrates tightly with vectorizers, InstCombine, inliner cost modeling, constant hoisting, interleaved access lowering, reduction recognition, and loop unroll decisions.

Risks are mostly cost-model drift and legality mismatches. Many costs are heuristic or explicitly provisional, especially SVE scalable vector `<vscale x 1 x eltty>` invalid costs, histogram base cost, gather/scatter overhead, BF16/FP16 conversion tables, division estimates, and ordered reduction penalties. InstCombine rewrites must preserve inactive-lane semantics, poison/undef behavior, strict FP restrictions, predicate widths, and scalable-vector legality. SME streaming-mode compatibility is conservative because calls to inline asm, intrinsics, or SME ABI routines are treated as potentially incompatible.

Study notes: read this file as the bridge between target facts and generic LLVM optimization choices. Key patterns are “return invalid to prevent selecting unsupported scalable forms,” “use cost tables for known legal MVTs,” and “fall back to `BaseT` when AArch64 has no special model.” For SVE work, understand predicate semantics before changing combines. For performance work, changes here can alter vectorization, unrolling, scalarization, inlining, and codegen shape across many tests even without touching instruction selection.

### Chunk 2: `chunk-7ca729e0bf5e-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetTransformInfo.cpp`

Partial view of AArch64 TargetTransformInfo cost/modeling logic. This chunk covers shuffle cost modeling, SVE tail-folding preferences, addressing-mode scaling cost, LSR cost ordering, and CodeGenPrepare operand-sinking profitability for AArch64/NEON/SVE/SME patterns.

**Purpose**
- Models target-specific transformation profitability for AArch64.
- Provides costs for vector shuffles, broadcasts, reverses, splices, subvector insertion, scalable-vector operations, addressing modes, loop strength reduction, and operand sinking.
- Guides LLVM middle-end/vectorizer/CodeGenPrepare decisions so IR transforms align with AArch64 instruction selection opportunities.

**Important symbols and behavior**
- `getShuffleCost(...)` visible tail:
  - Treats broadcast loads as free for code size when foldable into `LD1R`.
  - Uses perfect shuffle tables for fixed 4-lane 16/32-bit vectors.
  - Recognizes native shuffle forms: `ZIP`, `TRN`, `UZP`, `REV`, and non-zero lane splats.
  - Contains `ShuffleTbl` mapping `TTI::ShuffleKind` plus `MVT` to costs for NEON and SVE vector types.
  - Delegates scalable splice to `getSpliceCost`.
  - Models aligned fixed-vector `SK_InsertSubvector` as cheap register moves.
- `containsDecreasingPointers(...)`:
  - Scans loop loads/stores and uses `getPtrStride` through `PredicatedScalarEvolution`.
  - Returns true when any memory access has a negative stride.
- `preferFixedOverScalableIfEqualCost(bool IsEpilogue)`:
  - Honors `SVEPreferFixedOverScalableIfEqualCost` override.
  - Prefers fixed-width epilogue vectorization at equal cost.
  - Otherwise delegates to subtarget policy.
- `preferTailFoldingOverEpilogue(TailFoldingInfo *TFI)`:
  - Requires SVE.
  - Rejects interleaved memory groups.
  - Determines required tail-folding capabilities from reductions, recurrences, and reverse predicates.
  - Uses instruction-count threshold `SVETailFoldInsnThreshold`.
- `getScalingFactorCost(...)`:
  - Builds `TargetLoweringBase::AddrMode`.
  - Returns cost `1` for legal scaled register addressing when scale is neither `0` nor `1`.
  - Returns invalid cost if addressing mode is illegal.
- `shouldTreatInstructionLikeSelect(...)`:
  - Under `EnableOrLikeSelectOpt`, treats certain `or`, `add`, and `sub` instructions like selects.
- `isLSRCostLess(...)`:
  - Under `EnableLSRCostOpt`, compares LSR costs with AArch64-specific priority including register count, instruction count, base adds, recurrence cost, multiplications, scale, immediates, and setup.
- Operand-sinking helpers:
  - `isSplatShuffle`
  - `areExtractShuffleVectors`
  - `areExtractExts`
  - `isOperandOfVmullHighP64`
  - `shouldSinkVectorOfPtrs`
  - `shouldSinkVScale`
  - `isFNeg`
- `AArch64TTIImpl::isProfitableToSinkOperands(...)`:
  - Main profitability hook for sinking operands into the user block.
  - Handles AArch64 NEON/SVE/SME intrinsics, vector reductions, scalar/vector arithmetic, logical ops, gather/scatter pointer vectors, `vscale`, splats, extracts, extends, and FMA/fneg patterns.

**Dependencies visible in chunk**
- LLVM IR classes: `Instruction`, `LoadInst`, `StoreInst`, `ShuffleVectorInst`, `IntrinsicInst`, `GetElementPtrInst`, `InsertElementInst`, `CondBrInst`, `FPMathOperator`, `FixedVectorType`, `ScalableVectorType`, `VectorType`.
- LLVM analysis/lowering infrastructure: `Loop`, `PredicatedScalarEvolution`, `DominatorTree`, `TargetTransformInfo`, `TargetLoweringBase::AddrMode`, `InstructionCost`, `MVT`, `ElementCount`, `StackOffset`.
- Pattern-match utilities: `match`, `m_Shuffle`, `m_ZExtOrSExt`, `m_VScale`, `m_Shl`, `m_Mul`, `m_FNeg`, `m_Not`, `m_InsertElt`, `m_ExtractElt`, etc.
- AArch64-specific subtarget feature checks through `ST`: SVE, SVE2, SME, NEON, full FP16, tail-folding defaults.
- Cost/config flags visible by name: `SVEPreferFixedOverScalableIfEqualCost`, `TailFoldingOptionLoc`, `SVETailFoldInsnThreshold`, `EnableOrLikeSelectOpt`, `EnableLSRCostOpt`.

**Integration role**
- Feeds LLVM vectorizer and scalar optimization profitability decisions through `TargetTransformInfo`.
- Bridges target ISA capabilities with generic IR transforms.
- Helps CodeGenPrepare expose backend-selectable AArch64 patterns such as:
  - `LD1R` broadcast loads
  - `dup`
  - `trn`, `zip`, `uzp`, `rev`, `ext`
  - indexed lane multiply/FMA forms
  - `subl`/`uaddl`-style widened operations
  - `bic`, `orn`, `eon`, `bsl2n`
  - SME tile read/write index folding
  - SVE predicate/test and tail-folding forms

**Risks and edge cases**
- Cost tables are hand-maintained and may become stale as instruction selection or subtarget behavior changes.
- Several heuristics depend on exact IR shapes produced by earlier passes, especially CodeGenPrepare-style vector GEPs, splats, extracts, and extends.
- `areExtractShuffleVectors` rejects scalable types outright, so scalable-vector handling must be covered elsewhere.
- Tail folding avoids interleaved groups and small loops; thresholds and option masks directly affect vectorization strategy.
- Operand sinking can affect register allocation and scheduling; comments explicitly note possible pessimation for scalable-vector `or` with `BSL2N`.
- Some transforms are guarded by feature checks such as `hasFullFP16`, `hasNEON`, `hasSVE2`, `hasSME`; missing or incorrect feature modeling would change legality/profitability.

**Study notes**
- This file is a dense example of target-specific TTI: it does not emit instructions, but strongly shapes which IR forms reach instruction selection.
- The shuffle section is best read alongside AArch64 lowering for `ZIP/TRN/UZP/REV/EXT/TBL`.
- The operand-sinking logic is pattern-driven; small IR shape changes can prevent intended folds.
- SVE policy here balances scalable vectorization, fixed-width fallback, epilogue vectorization, and tail folding rather than always preferring scalable vectors.
