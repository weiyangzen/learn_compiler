# Research: sources/llvm-project/llvm/include/llvm/Analysis/IVDescriptors.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/IVDescriptors.h`
- Purpose: descriptors and recognizers for loop recurrences, reductions, and induction variables.
- Important symbols: `RecurKind`, `RecurrenceDescriptor`, nested `InstDesc`, `AddReductionVar`, `isReductionPHI`, `isFixedOrderRecurrence`, `InductionDescriptor`, `isInductionPHI`, `isFPInductionPHI`, `getCanonicalIntInduction`.
- Dependencies: `Loop`, `ScalarEvolution`, `PredicatedScalarEvolution`, `DemandedBits`, `AssumptionCache`, `DominatorTree`, `IntrinsicInst`, `StoreInst`.
- Integration role: canonical classification layer for vectorization and loop transforms, including integer/FP reductions, min/max/find patterns, and integer/pointer/FP inductions.
- Risks/study notes: this header encodes a lot of semantic policy. Min/max and find-pattern support has specialized rules around multiple uses and ordered FP math. Optional `DemandedBits`/`AssumptionCache` inputs indicate bitwidth minimization and assumption-aware reasoning are part of recognition.
