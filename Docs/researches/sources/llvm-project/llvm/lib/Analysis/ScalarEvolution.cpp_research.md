# Research: sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp/chunk-9d760c92b8a0-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp/chunk-9d760c92b8a0-00002-of-00003_research.md` |
| 3 | 524288-639933 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp/chunk-9d760c92b8a0-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9d760c92b8a0-00001-of-00003`

## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp`

**Purpose:** Implements LLVM’s ScalarEvolution analysis core for representing, uniquing, simplifying, and reasoning about scalar expressions, especially loop induction variables and recurrence expressions. This chunk covers SCEV object basics, expression folding/canonicalization, cast and arithmetic simplifiers, min/max modeling, GEP lowering, poison handling, PHI/addrec recognition, select/PHI pattern recognition, and early range/multiple utilities.

**Important symbols/configuration:**
- Global options tune precision vs compile time: `MaxBruteForceIterations`, `MaxSCEVCompareDepth`, `MaxArithDepth`, `MaxCastDepth`, `MaxAddRecSize`, `HugeExprThreshold`, `RangeIterThreshold`, `MaxPhiSCCAnalysisSize`, `UseExpensiveRangeSharpening`, `UseContextForNoWrapFlagInference`.
- `SCEV::computeAndSetCanonical()`, `print()`, `getType()`, `operands()` define common behavior for all SCEV node kinds.
- Factory/canonicalization entry points include `getConstant()`, `getVScale()`, `getAddExpr()`, `getMulExpr()`, `getAddRecExpr()`, `getUDivExpr()`, `getURemExpr()`, `getMinMaxExpr()`, `getSequentialMinMaxExpr()`, and cast builders.
- Expression uniquing is centered on `UniqueSCEVs`, `FoldingSetNodeID`, `SCEVAllocator`, and `SCEVUse`; users are tracked with `registerUser()`.
- Wrap reasoning uses `SCEV::NoWrapFlags`, `StrengthenNoWrapFlags()`, `proveNoWrapViaConstantRanges()`, `proveNoSignedWrapViaInduction()`, `proveNoUnsignedWrapViaInduction()`, and `willNotOverflow()`.
- PHI recognition uses `createSimpleAffineAddRec()`, `createAddRecFromPHI()`, `createAddRecFromPHIWithCasts()`, `SCEVInitRewriter`, `SCEVPostIncRewriter`, `SCEVShiftRewriter`, and `SCEVBackedgeConditionFolder`.
- Poison-aware reuse and sequential min behavior are handled by `SCEVPoisonCollector`, `impliesPoison()`, `getPoisonGeneratingValues()`, and `canReuseInstruction()`.

**Dependencies:** This implementation is tightly integrated with LLVM IR and analyses: `LoopInfo`, `DominatorTree`, `AssumptionCache`, `TargetLibraryInfo`, `DataLayout`, `ConstantRange`, `ValueTracking`, `InstructionSimplify`, `MemoryBuiltins`, `PatternMatch`, and SCEV-specific expression/pattern headers. It relies heavily on LLVM ADTs such as `SmallVector`, `SmallPtrSet`, `DenseMap`, `FoldingSet`, `APInt`, and `ArrayRef`.

**Integration role:** ScalarEvolution sits between LLVM IR and loop/optimization passes. It converts IR values, GEPs, PHIs, selects, arithmetic ops, casts, min/max idioms, and overflow intrinsics into canonical SCEV expressions. Other passes can then query trip counts, recurrence behavior, pointer offsets, nowrap facts, range facts, poison safety, and expression equivalence. GEPs are lowered into base-plus-offset SCEVs using `DataLayout`; PHIs may become `SCEVAddRecExpr` if loop recurrence structure is proven.

**Risks and subtleties:**
- Compile-time control is a major concern: many transforms are gated by recursion depth, expression-size, inline thresholds, and “tried” sets.
- No-wrap propagation is scope-sensitive. The code repeatedly avoids transferring `nuw`/`nsw` unless dominance, execution, or poison conditions justify it.
- Pointer handling is conservative: non-integral or unstable-representation pointers may return `CouldNotCompute`; pointer subtraction requires matching bases.
- `umin_seq` has special poison semantics and is intentionally not treated like ordinary commutative min/max.
- PHI/addrec recognition temporarily installs symbolic unknowns and must purge memoized results afterward.
- Several transformations depend on exact SCEV pointer identity after uniquing; cache invalidation matters when values are deleted, RAUW’d, or nowrap flags change.
- The chunk ends mid-function in `getRangeForUnknownRecurrence()`, so later range logic is not visible here.

**Study notes:** Read this file as a layered system: first node representation and uniquing, then canonical arithmetic folders, then cast/nowrap/range reasoning, then IR pattern importers. The most important invariant is that SCEVs are canonical, acyclic, uniqued, and comparable by pointer identity. The hardest parts are not the algebraic folds themselves, but proving when flags, casts, pointer arithmetic, and poison behavior can be modeled without changing IR semantics.

### Chunk 2: `chunk-9d760c92b8a0-00002-of-00003`

## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp`

This chunk implements major parts of LLVM ScalarEvolution’s range analysis, SCEV construction, loop trip-count computation, loop-exit reasoning, cache invalidation, and predicate implication logic. It is core optimizer analysis code: many later loop/vectorization/canonicalization decisions depend on these routines being conservative, termination-safe, and precise enough.

Key visible symbols and responsibilities:

- `getRangeRefIter()` / `getRangeRef()` compute `ConstantRange`s for SCEVs with unsigned or signed hints, caching in `UnsignedRanges` / `SignedRanges`. They handle constants, casts, add/mul/udiv, add recurrences, min/max SCEVs, unknown IR values, PHIs, vscale, metadata ranges, known bits, sign bits, pointer dereferenceable/alignment facts, and recurrence-derived ranges.
- `RangeRefPHIAllowedOperands()` prevents recursive PHI range analysis from entering cycles. It permits select-like PHIs and operands dominated by the PHI, but is deliberately conservative.
- `getRangeForAffineAR()`, `getRangeForAffineNoSelfWrappingAR()`, and `getRangeViaFactoring()` sharpen ranges for affine add recurrences using max backedge counts, no-wrap facts, symbolic bounds, and select-pattern factoring.
- `getNoWrapFlagsFromUB()`, `isSCEVExprNeverPoison()`, and `isAddRecNeverPoison()` decide when IR nowrap/disjoint flags can safely propagate into SCEV flags. These depend on poison/UB reasoning and must-execute style dominance checks.
- `createSCEVIter()`, `getOperandsToCreate()`, and `createSCEV()` construct SCEV expressions iteratively to avoid deep recursion. They cover binary operators, casts, GEPs, PHIs, selects, calls, invokes, and intrinsics such as `abs`, `umin/umax`, `smin/smax`, `uadd_sat`, `usub_sat`, `vscale`, `annotation`, and `start_loop_iterations`.
- Trip-count APIs include `getTripCountFromExitCount()`, small constant trip count/multiple helpers, `getExitCount()`, `getBackedgeTakenCount()`, predicated variants, and `BackedgeTakenInfo` accessors.
- `computeBackedgeTakenCount()`, `computeExitLimit()`, `computeExitLimitFromCond*()`, `computeExitLimitFromICmp()`, and switch/shift helpers derive exact, symbolic max, and constant max loop exit counts from branch conditions.
- `howFarToZero()`, `howFarToNonZero()`, `howManyLessThans()`, and related helpers solve common loop-exit forms, including affine equations modulo bitwidth, unit strides, no-self-wrap recurrences, and quadratic add recurrences.
- Cache invalidation is handled by `forgetAllLoops()`, `forgetLoop()`, `forgetTopmostLoop()`, `forgetValue()`, `forgetLcssaPhiWithNewPredecessor()`, and disposition-specific invalidation.
- Predicate reasoning is implemented through `SimplifyICmpOperands()`, `isKnownPredicate()`, `evaluatePredicate()`, `isLoopBackedgeGuardedByCond()`, `isBasicBlockEntryGuardedByCond()`, `isImpliedCond*()`, range/no-overflow/min-max/addrec-start reasoning, guard/assume scanning, and merge/PHI implication.

Important dependencies visible in this chunk:

- LLVM IR classes: `Value`, `Instruction`, `PHINode`, `BinaryOperator`, `ICmpInst`, `SwitchInst`, `CallBase`, `IntrinsicInst`, `GEPOperator`, `ConstantInt`, `ConstantExpr`.
- Analysis infrastructure: `DominatorTree DT`, `LoopInfo LI`, `AssumptionCache AC`, `TargetLibraryInfo TLI`, `DataLayout`.
- Integer/range primitives: `APInt`, `ConstantRange`, `KnownBits`, `ComputeNumSignBits`, `computeKnownBits`.
- SCEV hierarchy and matchers: `SCEVAddRecExpr`, `SCEVUnknown`, `SCEVConstant`, `SCEVNAryExpr`, cast/min/max expressions, `m_scev_*` patterns.
- Control flags/configuration visible here include `RangeIterThreshold`, `UseExpensiveRangeSharpening`, `EnableFiniteLoopControl`, `VerifyIR`, `MaxBruteForceIterations`, `MaxConstantEvolvingDepth`, and `MaxSCEVOperationsImplicationDepth`.

Integration role:

- This code is the bridge between LLVM IR facts and abstract SCEV facts. It translates IR expressions into SCEV form, uses SCEV to reason about ranges and loop exits, and feeds trip counts and predicates back into range/no-wrap reasoning.
- It is tightly coupled to loop optimization correctness: backedge counts, no-wrap flags, and predicate implications can enable stronger transforms, but wrong answers would miscompile.
- The invalidation paths show this analysis is cached aggressively and must be explicitly forgotten when loop structure, values, PHIs, or LCSSA shape change.

Main risks and correctness sensitivities:

- Infinite recursion and compile-time blowups are recurring hazards. The code uses iterative construction, depth limits, pending sets, conservative PHI filtering, and reentrancy guards.
- Poison/UB reasoning is subtle. Propagating NSW/NUW into SCEV requires proving the defining instruction executes whenever the SCEV value is relevant.
- Bitwidth handling is critical around pointer casts, shift counts, APInt extension/truncation, vscale, signed vs unsigned ranges, and quadratic/linear equation solving.
- Exact, symbolic maximum, and constant maximum trip counts have different semantics. Mixing them incorrectly would overstate loop bounds.
- Predicate implication relies on dominance, assumes, guards, loop latch structure, and available-at-loop-entry checks; each is a source of precision and potential unsoundness.
- Several paths intentionally return `CouldNotCompute` or full ranges to preserve correctness when proof conditions are not met.

Study notes:

- Read this chunk as three intertwined systems: SCEV construction, range/trip-count analysis, and predicate implication.
- The code prefers conservative failure over speculative inference; many helper functions are designed to bail out when dominance, bitwidth, no-wrap, or loop-shape assumptions are not provable.
- `ConstantRange` is the central abstraction for narrowing values, while `APInt` operations encode modular integer arithmetic precisely.
- PHI handling is especially important: PHIs can be add recurrences, select-like expressions, constant-evolving values, or opaque unknowns depending on loop shape and safety checks.

### Chunk 3: `chunk-9d760c92b8a0-00003-of-00003`

## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolution.cpp`

Partial chunk covering ScalarEvolution trip-count solving, cache lifetime, verification, pass integration, predicates, predicated SCEV, and loop guard rewriting.

**Purpose:** Implements core pieces of LLVM’s Scalar Evolution analysis: deriving loop backedge/exit counts, reasoning about add recurrences, preserving and invalidating SCEV caches, printing/verifying analysis results, and applying runtime predicates/loop-entry guards to refine expressions.

**Important symbols and behavior:**

- `ScalarEvolution::howManyLessThans(...)` computes exit limits for `<` loop conditions involving affine add recurrences. It handles signed/unsigned comparisons, no-wrap reasoning, positive/unknown strides, finite-loop assumptions, invariant and non-invariant RHS, pointer-to-int conversion, symbolic max counts, and predicated addrec conversion.
- `ScalarEvolution::howManyGreaterThans(...)` handles `>` conditions for decreasing IVs by negating the step. It is marked with a FIXME about possible overflow in the final formula.
- `SCEVAddRecExpr::getNumIterationsInRange(...)` solves constant add recurrence iteration counts inside a `ConstantRange`, supporting affine and some quadratic recurrences.
- `SCEVAddRecExpr::getPostIncExpr(...)` explicitly builds a post-increment addrec rather than relying on generic simplification.
- `ScalarEvolution::{containsUndefs, containsErasedValue, getElementSize}` provide utility checks and load/store element sizing.
- `SCEVCallbackVH` hooks deleted/RAUW values to invalidate SCEV mappings.
- `ScalarEvolution` constructor/destructor/move constructor manage analysis dependencies, guard detection, uniqued SCEVs, unknown values, and memoized state.
- `PrintLoopInfo`, `ScalarEvolution::print`, and stream operators for dispositions implement human-readable analysis dumps.
- `getLoopDisposition` / `computeLoopDisposition` classify SCEVs as loop invariant, uniform, computable, or variant.
- `getBlockDisposition` / `computeBlockDisposition` classify whether SCEVs dominate blocks.
- `forgetBackedgeTakenCounts`, `forgetMemoizedResults`, and `forgetMemoizedResultsImpl` invalidate cached ranges, dispositions, values-at-scopes, BE counts, fold caches, and dependency users.
- `verify()` rebuilds a fresh `ScalarEvolution` and compares cached trip counts, value mappings, users, dispositions, fold caches, and constant multiple cache integrity.
- New PM integration appears through `ScalarEvolutionAnalysis::run`, `ScalarEvolutionVerifierPass`, `ScalarEvolutionPrinterPass`, and `invalidate`.
- Legacy PM integration appears through `ScalarEvolutionWrapperPass`.
- Predicate infrastructure includes `SCEVComparePredicate`, `SCEVWrapPredicate`, `SCEVUnionPredicate`, `SCEVPredicateRewriter`, and `PredicatedScalarEvolution`.
- `LoopGuards` collects dominating assumptions, guards, branch conditions, PHI-derived min/max facts, divisibility facts, and not-equal facts, then rewrites SCEVs using min/max constraints.

**Dependencies visible in the chunk:**

- LLVM IR and analysis types: `Function`, `Value`, `Instruction`, `PHINode`, `LoadInst`, `StoreInst`, `BasicBlock`, `Loop`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `TargetLibraryInfo`.
- LLVM SCEV expression hierarchy: `SCEV`, `SCEVAddRecExpr`, `SCEVUnknown`, `SCEVConstant`, min/max SCEVs, extend/truncate SCEVs, `SCEVCouldNotCompute`.
- LLVM utility infrastructure: `APInt`, `ConstantRange`, `SmallVector`, `SmallPtrSet`, `DenseMap`, `FoldingSetNodeID`, `CallbackVH`, `raw_ostream`, pattern matchers, pass manager APIs.
- Intrinsics: `llvm.experimental.guard`.
- Analysis validity depends on `AssumptionAnalysis`, `DominatorTreeAnalysis`, and `LoopAnalysis`.

**Integration role:**

This chunk is central to LLVM loop optimization. It provides trip-count information used by transforms that need loop bounds, proves predicates from guards/assumptions, supports runtime loop versioning through predicated SCEV, and exposes both new and legacy pass manager entry points. The verification logic protects downstream transforms from stale ScalarEvolution state after IR mutation.

**Risks and edge cases:**

- Trip-count formulas are highly sensitive to overflow, poison, nowrap flags, stride sign, and loop finiteness. Several paths conservatively return `CouldNotCompute`.
- `howManyGreaterThans` explicitly notes a possible overflow FIXME.
- Unknown or zero stride handling relies on strong assumptions: finite loop, no abnormal exits, sole controlling exit, and sometimes invariant RHS.
- Pointer SCEVs are preserved for guard checks but converted for arithmetic; failed lossless conversion aborts computation.
- Predicate conversion must avoid adding predicates known false and rejects wrap predicates from outer loops.
- Cache invalidation is complex: missed dependency tracking can leave stale ranges, dispositions, BE counts, or value mappings.
- `LoopGuards` intentionally limits recursive condition collection depth for compile-time reasons, so precision is bounded.
- Rewrite preservation of NUW/NSW is guarded by range containment checks; incorrect preservation would be unsound.

**Study notes:**

- Read `howManyLessThans` as a layered proof: find affine IV, prove usable stride/no-wrap facts, normalize pointer/integer arithmetic, compute exact count if possible, otherwise compute max bounds.
- Distinguish exact backedge count, constant max backedge count, and symbolic max backedge count; `ExitLimit` carries all three plus predicates.
- `LoopDisposition` answers “how does this SCEV vary with respect to a loop?” while `BlockDisposition` answers “is this SCEV available/dominating at a block?”
- Predicated SCEV is LLVM’s mechanism for saying “this expression has this simpler addrec form if runtime predicates hold.”
- Loop guard rewriting converts dominating facts like `x < C`, `x >= C`, `x != y`, and `x % k == 0` into constrained SCEV forms such as min/max expressions or aligned multiples.
