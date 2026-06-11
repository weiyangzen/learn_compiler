# Research: sources/llvm-project/llvm/lib/Analysis/InstructionSimplify.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Analysis/InstructionSimplify.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Analysis/InstructionSimplify.cpp/chunk-6514982fae18-00001-of-00002_research.md` |
| 2 | 262144-297564 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Analysis/InstructionSimplify.cpp/chunk-6514982fae18-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6514982fae18-00001-of-00002`

## `sources/llvm-project/llvm/lib/Analysis/InstructionSimplify.cpp`

This chunk is the front and large middle of LLVM’s instruction simplifier implementation. Its purpose is to fold LLVM IR instructions to existing values or constants without creating new instructions, preserving InstSimplify’s contract: return `nullptr` if no simplification is possible, otherwise return an already-available `Value` or `Constant`.

Important symbols and configuration:
- `RecursionLimit = 3` bounds recursive simplification.
- `STATISTIC(NumExpand)` and `STATISTIC(NumReassoc)` track distributive expansion and reassociation wins.
- Public wrappers such as `llvm::simplifyAddInst`, `simplifySubInst`, `simplifyICmpInst`, `simplifySelectInst`, `simplifyGEPInst`, `simplifyBinOp`, and `simplifyCmpInst` delegate to static helpers with recursion depth.
- `SimplifyQuery` is central: it carries `DataLayout`, `TargetLibraryInfo`, `AssumptionCache`, `DominatorTree`, context instruction, undef policy, and instruction-info queries.
- Pattern matching is heavily based on `llvm::PatternMatch`, plus `ValueTracking` queries like `computeKnownBits`, `isKnownNonZero`, `computeConstantRange`, `computeKnownFPClass`, and dominance/implied-condition helpers.

Core implementation areas visible:
- Integer binop folds: `add`, `sub`, `mul`, `sdiv/udiv`, `srem/urem`, shifts, `and/or/xor`.
- Floating-point folds: `fneg`, `fadd`, `fsub`, `fmul`, `fdiv`, `frem`, plus shared NaN/undef/poison handling through `simplifyFPOp`.
- Comparison folds: rich `icmp` and `fcmp` handling using constants, casts, known bits, ranges, min/max idioms, dominating assumes, pointer comparison reasoning, and select/phi threading.
- Select folds: constant conditions, boolean select identities, poison/undef branch elimination, bit-test patterns, min/max selects, equivalence substitution, and special PHI induction recognition.
- Aggregate/vector/GEP folds: `insertvalue`, `extractvalue`, `insertelement`, `extractelement`, `shufflevector`, and `getelementptr`.
- Intrinsic simplification begins near the end, including unary intrinsic idempotence, min/max intrinsic handling, AArch64 SVE reductions, and part of `simplifyBinaryIntrinsic`.

Dependencies and integration role:
- This file sits in `llvm/lib/Analysis` and implements APIs declared by `llvm/Analysis/InstructionSimplify.h`.
- It integrates with constant folding (`ConstantFolding.h`), value tracking (`ValueTracking.h`), assumptions, dominance, target library info, data layout, memory object-size logic, intrinsic definitions, and IR instruction classes.
- It is used by optimizer passes that want cheap canonical simplifications without materializing new IR, complementing but not replacing InstCombine.

Risks and correctness sensitivities:
- Poison and undef semantics are a major risk surface. Many folds explicitly distinguish poison, undef, `freeze`, poison-generating flags, `nuw/nsw/exact/disjoint`, and `Q.CanUseUndef`.
- Pointer folds are conservative but subtle: provenance, object overlap, noalias allocation calls, null-pointer-defined behavior, addrspace/index width, and non-inbounds offsets all affect legality.
- FP folds depend on fast-math flags, strict FP exception behavior, rounding mode, NaN/sign-zero/infinity behavior, and target/context availability.
- Recursive simplification can become expensive or circular; helpers decrement `MaxRecurse`, avoid PHI cycles, and skip some select/phi threading where it only costs compile time.
- Some comments flag known limitations or hazards, such as overlap with InstCombine, FIXME around malloc comparison folding, and TODOs for range analysis or strict FP handling.

Study notes:
- Read this file as a catalog of legality-preserving local folds, not as an IR-rewriting pass.
- For any proposed new fold, first classify whether it returns an existing value/constant only, whether it refines poison/undef, and whether it depends on flags or dominance.
- The recurring pattern is: constant fold first, handle poison/undef, handle algebraic identities, query known facts, then try recursive/select/PHI threading if profitable.
- Many transforms are intentionally duplicated from or adjacent to InstCombine logic; the distinction is that InstSimplify cannot create helper instructions and must be more conservative about returning values that do not dominate or that change poison behavior.
- This chunk ends mid-`simplifyBinaryIntrinsic`, so intrinsic coverage here is incomplete.

### Chunk 2: `chunk-6514982fae18-00002-of-00002`

## `sources/llvm-project/llvm/lib/Analysis/InstructionSimplify.cpp`

This chunk implements late portions of LLVM’s instruction simplification logic, especially intrinsic-call folding, generic instruction dispatch, load simplification, freeze simplification, and recursive use simplification.

Important symbols and behavior:
- `simplifyBinaryIntrinsic(...)` handles many intrinsic-specific folds:
  - min/max intrinsics: identity operands, constants at saturation limits, nested min/max removal, known compare-based selection.
  - compare intrinsics `scmp`/`ucmp`: folds to `0`, `1`, or `-1` when ordering is provable.
  - overflow intrinsics: folds undef/zero/self cases to constant `{value, overflow}` structs.
  - saturating arithmetic: folds zero, all-ones, undef, and self-subtraction cases.
  - floating min/max variants: optimizes constants while accounting for NaN-quieting latitude allowed by LLVM IR.
  - vector intrinsics: recognizes extract-after-insert and SVE integer reductions.
- `simplifyIntrinsic(...)` dispatches intrinsic calls by arity:
  - propagates poison for poison-propagating intrinsics.
  - handles zero-operand `vscale` via `getVScaleRange`.
  - delegates unary/binary cases.
  - handles masked load/gather, funnel shifts, FMA, fixed-point multiply, vector insert/splice, constrained FP ops, GC relocate, and VP reverse.
- `tryConstantFoldCall(...)` constant-folds calls only when the callee is foldable and all non-metadata arguments are constants.
- `llvm::simplifyCall(...)` is the public call simplifier:
  - refuses `musttail`.
  - folds `call undef` / `call null` to poison.
  - tries constant folding before intrinsic-specific simplification.
- `simplifyFreezeInst(...)` removes `freeze` only when `isGuaranteedNotToBeUndefOrPoison` proves the operand is already safe.
- `llvm::simplifyLoadInst(...)` folds non-volatile loads from constant pointers or constant globals with definitive initializers, including uniform initializer loads and constant-offset stripping through invariant groups.
- `simplifyInstructionWithOperands(...)` is the central opcode dispatcher from an `Instruction` plus replacement operands to the relevant simplifier.
- `replaceAndRecursivelySimplifyImpl(...)` performs RAUW-driven recursive simplification over users using a `SmallSetVector` worklist.
- `getBestSimplifyQuery(...)` builds `SimplifyQuery` from legacy pass managers, loop analysis results, or the new analysis manager.

Dependencies visible in this chunk:
- LLVM IR classes: `Instruction`, `CallBase`, `Function`, `IntrinsicInst`, `LoadInst`, `GlobalVariable`, `PHINode`, `ConstrainedFPIntrinsic`, `GCRelocateInst`.
- Analysis/query infrastructure: `SimplifyQuery`, `DataLayout`, `TargetLibraryInfo`, `DominatorTree`, `AssumptionCache`, `LoopStandardAnalysisResults`.
- Constant and value reasoning helpers: `match`, `computeKnownBits`, `ConstantFoldCall`, `ConstantFoldInstOperands`, `ConstantFoldLoadFromConstPtr`, `computeConstantRangeIncludingKnownBits`, `isICmpTrue`.
- APInt/constant-range machinery for integer, vector, and scalable-vector reasoning.

Integration role:
- This file is a central analysis utility used by optimization passes to replace instructions with simpler equivalent values without creating new instructions.
- It connects local algebraic reasoning, intrinsic semantics, target-library folding, constant folding, and analysis results through `SimplifyQuery`.
- Recursive simplification support lets callers collapse one instruction and then opportunistically simplify dependent users.

Risks and sharp edges:
- Many folds depend on LLVM IR poison/undef semantics; incorrect use of `Q.isUndefValue`, `getWithoutUndef`, or poison propagation can miscompile.
- Floating min/max handling explicitly relaxes exact IEEE behavior around NaN quieting; changes here need careful IR-spec justification.
- Vector scalable/fixed handling differs: scalable splats are supported, but non-splat elementwise vector constants require fixed element counts.
- `replaceAndRecursivelySimplifyImpl` casts users to `Instruction`; it assumes instruction users in the contexts where it is called.
- Call simplification avoids `musttail` because replacing it without guaranteed DCE could violate tail-call constraints.
- Load folding is intentionally conservative around volatility, global definitiveness, and offset reconstruction.

Study notes:
- Track the simplification ladder: constant folding first, then intrinsic-specific logic, then opcode-specific dispatch.
- Pay close attention to when simplifiers may return an existing operand versus a newly constructed constant.
- For intrinsic additions, the relevant decision points are arity in `simplifyIntrinsic` and semantic category in unary/binary helpers.
- For correctness review, focus on poison/undef, fast-math flags, constrained FP exception/rounding behavior, and scalable-vector bounds.
