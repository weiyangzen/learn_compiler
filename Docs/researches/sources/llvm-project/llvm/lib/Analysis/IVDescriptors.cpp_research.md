# Research: sources/llvm-project/llvm/lib/Analysis/IVDescriptors.cpp

Source group: `group-006253-dcace00363dd`
Grouped report: `Docs/researches/groups/group-006253-dcace00363dd_research.md`

## `sources/llvm-project/llvm/lib/Analysis/IVDescriptors.cpp`
- Purpose: recognizes induction variables and many recurrence/reduction forms used by loop analyses/vectorization, including integer/FP arithmetic, min/max, any-of, find-last, and ordered FP reductions.
- Important symbols:
  - `RecurrenceDescriptor` helpers: `AddReductionVar`, `isReductionPHI`, `isRecurrenceInstr`, `getMinMaxRecurrence`, `isAnyOfPattern`, `isFindPattern`, `isConditionalRdxPattern`, `isFixedOrderRecurrence`, `getReductionOpChain`.
  - Type/cast helpers: `lookThroughAnd`, `computeRecurrenceType`, `collectCastInstrs`, `getCastsForInductionPHI`.
  - `InductionDescriptor` helpers: `isFPInductionPHI`, `isInductionPHI` overloads, `getCanonicalIntInduction`, `getConstIntStepValue`.
- Dependencies:
  - `DemandedBits`, `LoopInfo`, `ScalarEvolution` and `PredicatedScalarEvolution`, `ValueTracking`, `DominatorTree`, `KnownBits`, `PatternMatch`.
- Integration role:
  - Supplies canonicalized loop-carried induction/reduction descriptions to vectorization and other loop transforms.
  - Bridges scalar IR patterns to semantic categories (`RecurKind`, induction kind, exact/ordered FP constraints, redundant casts).
- Risks/quirks visible here:
  - Matching is intentionally shape-sensitive: many recognizers require header PHIs, a loop preheader/latch, and specific def-use/topology constraints.
  - Type-promoted integer reductions depend on speculative look-through of masking casts and later cleanup by InstCombine.
  - Ordered FP support is narrow: only specific `FAdd`/`FMulAdd` shapes qualify without reassociation.
- Study notes:
  - Reduction scanning allows invariant-address stores inside the loop, but all such stores must target the same loop-invariant location and reflect the final reduction value.
  - Min/max recognition separately tracks fast-math requirements and can classify integer and floating-point flavors.
  - `FindLast`/`AnyOf` are modeled as select/cmp idioms rather than simple arithmetic recurrences, which explains the special-case logic around PHIs and select users.
