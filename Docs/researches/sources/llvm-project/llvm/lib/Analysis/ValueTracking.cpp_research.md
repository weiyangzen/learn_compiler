# Research: sources/llvm-project/llvm/lib/Analysis/ValueTracking.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Analysis/ValueTracking.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Analysis/ValueTracking.cpp/chunk-66ed00bff3ea-00001-of-00002_research.md` |
| 2 | 262144-400244 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Analysis/ValueTracking.cpp/chunk-66ed00bff3ea-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-66ed00bff3ea-00001-of-00002`

## `sources/llvm-project/llvm/lib/Analysis/ValueTracking.cpp`

This chunk implements a large part of LLVM’s value property analysis: known integer bits, non-zero/non-null reasoning, sign-bit counts, floating-point class/sign reasoning, constant aggregate extraction, string constant analysis, and pointer underlying-object helpers. These routines are core analysis utilities used by simplification, instcombine, library-call folding, alias/capture reasoning, and target-aware optimizations.

Important symbols and entry points visible here include `computeKnownBits()`, `MaskedValueIsZero()`, `ComputeNumSignBits()`, `ComputeMaxSignificantBits()`, `isKnownNonZero()`, `isKnownNonEqual()`, `isKnownToBeAPowerOfTwo()`, `computeKnownFPClass()`, `cannotBeNegativeZero()`, `isKnownNeverNaN()`, `isKnownIntegral()`, `FindInsertedValue()`, `getConstantDataArrayInfo()`, `getConstantStringInfo()`, `GetStringLength()`, `getIntrinsicForCallSite()`, and pointer-alias helpers such as `getArgumentAliasingToReturnedPointer()` and `isIntrinsicReturningPointerAliasingArgumentWithoutCapturing()`. The file also exposes targeted helper logic for `KnownBits`, `KnownFPClass`, `ConstantRange`, range metadata, assumptions, dominating conditions, PHI recurrences, vector demanded elements, GEP offsets, and intrinsic-specific semantics.

Configuration visible in this chunk is minimal but important: `DomConditionsMaxUses` is a hidden command-line option limiting how many uses are scanned for dominating comparisons, and `MaxInstrsToCheckForFree` bounds scans between assumptions and context instructions. Recursion is guarded throughout by `MaxAnalysisRecursionDepth`, reducing compile-time blowups and preventing infinite PHI/recurrence walks.

Dependencies are broad across LLVM analysis and IR infrastructure: `AssumptionCache`, `DomConditionCache`, `DominatorTree`, `LoopInfo`, `TargetLibraryInfo`, `ConstantFolding`, `InstructionSimplify`, `GuardUtils`, `Loads`, `VectorUtils`, `KnownBits`, `KnownFPClass`, `ConstantRange`, `APInt`, `APFloat`, target intrinsic definitions for AArch64/AMDGPU/RISCV/X86, and `DataLayout`. Pattern matching via `llvm::PatternMatch` is central; many analyses are expressed as recognizers for canonical IR idioms.

The integer known-bits path starts with wrappers that construct `SimplifyQuery` and demanded-element masks, then delegates to recursive `computeKnownBits()`. It handles constants, pointers, vector constants, arguments with range attributes, aliases, operators, globals, pointer alignment, assumptions, and dominating branch conditions. Operator handling covers arithmetic, bitwise ops, casts, selects, PHIs, calls/invokes, vector shuffles/inserts/extracts, GEPs, overflow intrinsics, and target intrinsics. Notable idioms include bit isolation (`x & -x`), masks, add/sub/mul nowrap propagation, lerp-like graphics expressions, signed min/max clamps, vector horizontal operations, `vscale`, RISCV `vsetvli`, AMDGPU mbcnt, and x86 packed multiply/high/horizontal intrinsics.

The non-zero/non-null analysis combines constants, attributes, range metadata, assumptions, dominating comparisons, load/store/division implications, GEP inbounds/nuw reasoning, PHI recurrences, select-arm conditions, and intrinsic-specific behavior. Pointer nullness is context-sensitive and depends on address-space null semantics, `nonnull`/`dereferenceable`, `byval`/`inalloca`, returned-argument aliasing, and control dominance.

The floating-point class analysis computes possible FP classes and sign information using `KnownFPClass`. It respects `nofpclass`, fast-math flags, assumptions, branch context, denormal modes, and many FP intrinsics. It models operations such as `fabs`, `copysign`, `fma`, `sqrt`, trigonometric functions, min/max variants, `canonicalize`, reductions, rounding, exponent/log functions, `powi`, `ldexp`, AMDGPU FP intrinsics, casts, PHIs, bitcasts from integer bits, and sign-bit tests derived from integer comparisons over bitcasts.

Integration role: this file is a foundational query layer, not a pass by itself. Other LLVM transforms ask it questions like “is this value non-zero?”, “which bits are known?”, “can this be NaN?”, “does this pointer alias a returned argument?”, or “can this library call be folded?”. Its answers enable simplification while attempting to preserve poison/undef, dominance, assumptions, metadata, target semantics, and vector demanded-lane precision.

Key risks are precision versus compile-time cost, especially around assumptions, dominating conditions, PHIs, recursive recurrences, and user scans. Many paths explicitly cap recursion or scan sizes. Correctness risks cluster around poison/undef handling, context-sensitive assumptions, nowrap/exact flags, inbounds GEP semantics, null-pointer address-space rules, scalable vectors, denormal modes, and target intrinsics. Several comments mark unsupported or conservative cases, especially scalable vectors, vector GEPs, richer recurrence reasoning, and some FP/intrinsic edge cases.

Study notes: read this file as a library of small IR facts rather than one linear algorithm. The common pattern is: derive cheap local facts, recurse through operands with demanded elements and bounded depth, refine with metadata/attributes/context, then intersect or union depending on whether facts must hold for all alternatives. Pay close attention to the distinction between `KnownBits::unionWith()` and `intersectWith()`, because the naming reflects combining constraints rather than normal set intuition. Also track when context is stripped with `getWithoutCondContext()` for PHI/recurrence analysis; that prevents reusing facts at the wrong program point.

### Chunk 2: `chunk-66ed00bff3ea-00002-of-00002`

## `sources/llvm-project/llvm/lib/Analysis/ValueTracking.cpp`

This chunk implements mid-level LLVM IR value analysis utilities: identifying pointer bases, proving speculation safety, reasoning about overflow, undef/poison, min/max select idioms, recurrence shapes, implied conditions, and constant ranges. The code is conservative by design: most helpers return “unknown”/`false` when they cannot prove a fact cheaply and safely.

**Important symbols and behavior**

- `getUnderlyingObjects()`, `getUnderlyingObjectAggressive()`, `getUnderlyingObjectsForCodeGen()` trace pointer-producing values through casts, selects, PHIs, and limited `ptrtoint`/arithmetic/`inttoptr` patterns. Loop PHIs are treated carefully using `LoopInfo` to avoid conflating objects that change every iteration.
- `findAllocaForValue()` follows casts, PHIs, selects, zero-offset GEPs, and returned call operands to identify a unique backing `AllocaInst`.
- `isSafeToSpeculativelyExecuteWithOpcode()` encodes which instructions can be moved/speculated. Div/rem require safe constants, loads require dereferenceability/alignment proof, calls require `speculatable`, and terminators/memory/effectful ops are rejected.
- Overflow helpers such as `computeOverflowForUnsignedMul()`, `computeOverflowForSignedAdd()`, `computeOverflowForUnsignedSub()`, and `computeOverflowForSignedSub()` combine `ConstantRange`, `KnownBits`, no-wrap flags, sign-bit counts, dominating conditions, and special algebraic patterns.
- `isOverflowIntrinsicNoWrap()` recognizes guarded uses of `*_with_overflow` intrinsics by checking `extractvalue` users and `DominatorTree` dominance from the no-overflow branch edge.
- Undef/poison analysis is centered around `canCreateUndefOrPoison()`, `canCreatePoison()`, `propagatesPoison()`, `isGuaranteedNotToBeUndefOrPoison()`, `programUndefinedIfUndefOrPoison()`, and `mustExecuteUBIfPoisonOnPathTo()`. These reason about instruction semantics, attributes, metadata, branch/switch conditions, assumptions, and bounded local use scanning.
- Select-pattern matching recognizes integer and floating min/max, clamp forms, abs/nabs, inverted/not-disguised min/max, and min/max-of-min/max forms. Main entry points include `matchSelectPattern()`, `matchDecomposedSelectPattern()`, `getSelectPattern()`, `getMinMaxPred()`, `getMinMaxIntrinsic()`, and inverse/limit helpers.
- `matchSimpleRecurrence()`, `matchSimpleBinaryIntrinsicRecurrence()`, and `matchSimpleTernaryIntrinsicRecurrence()` detect simple PHI recurrences where a PHI feeds a binary or ternary operation that feeds back into the PHI.
- `isImpliedCondition()` and related static helpers prove whether one condition implies another using matching compares, constant ranges, boolean `and`/`or`/`select`, same operands, signed/unsigned relation rules, and a cheap dominating predecessor branch check.
- `computeConstantRange()` derives integer ranges from constants, binary operators, intrinsics, selects, truncs, FP-to-int casts, argument/call range attributes, range metadata, `frexp`, and applicable `llvm.assume`.
- `findValuesAffectedByCondition()` identifies values whose known bits/ranges/FP class may be affected by a condition or assume, including compare operands and supported derived expressions.
- `collectPossibleValues()` enumerates a bounded set of immediate constants reachable through select/PHI trees.

**Dependencies and integration**

This code depends heavily on LLVM IR classes (`Value`, `Instruction`, `Operator`, `PHINode`, `SelectInst`, `CallBase`, `IntrinsicInst`), pattern-match helpers (`match`, `m_*`), numeric abstractions (`APInt`, `APFloat`, `ConstantRange`, `ConstantFPRange`, `KnownBits`), and analyses/configuration (`SimplifyQuery`, `AssumptionCache`, `DominatorTree`, `LoopInfo`, `TargetLibraryInfo`, `DataLayout`, `InstrInfoQuery`). It also consumes IR attributes and metadata such as `noundef`, `dereferenceable`, no-wrap flags, fast-math flags, and `!range`.

Its integration role is foundational analysis for optimization passes: it supplies reusable facts about values without transforming IR directly. InstCombine, vectorizers, loop optimizers, codegen preparation, and simplification logic can use these helpers to justify rewrites, speculation, min/max canonicalization, range tightening, alias/object reasoning, and UB/poison-preserving transformations.

**Risks and correctness sensitivities**

- Pointer-base reasoning is delicate around returned pointer aliases, capture behavior, PHIs in loops, and `ptrtoint` arithmetic. The visible comment stresses staying in sync with capture tracking to avoid noalias miscompiles.
- Undef/poison reasoning is high risk. The distinction between undef and poison affects branch conditions, shifts, vector operations, calls, intrinsics, no-wrap flags, metadata, and `freeze`.
- Floating min/max recognition must preserve NaN and signed-zero semantics. The code explicitly rejects patterns unless fast-math flags or known non-zero/non-NaN facts make them safe.
- Dominance reasoning is mixed: some paths use `DominatorTree`, while `getDomPredecessorCondition()` intentionally uses a cheap single-predecessor check. That limits precision but avoids heavier analysis.
- Many routines use recursion or scan limits (`MaxAnalysisRecursionDepth`, local instruction scan limit, visited caps). These protect compile time but create conservative failures.
- Vector handling is cautious, especially for scalable vectors and undef/poison elements in constants.

**Study notes**

Read this chunk as a collection of proof engines, not transformations. Most functions answer “can we prove X?” and must be sound under LLVM’s UB, poison, and attribute semantics. The recurring pattern is: try simple structural matches, refine with `KnownBits`/`ConstantRange`/metadata/assumptions, then bail out conservatively. For modifications, tests should cover poison/undef, vector lanes, signed-zero/NaN behavior, dominance context, no-wrap flags, and compile-time bounded recursion.
