# Research: sources/llvm-project/llvm/include/llvm/Analysis/DemandedBits.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/DemandedBits.h`
- Purpose: function analysis computing which result bits are actually demanded by uses, enabling dead-bit reasoning and simplification.
- Important symbols: `DemandedBits::getDemandedBits(Instruction*)`, `getDemandedBits(Use*)`, `isInstructionDead`, `isUseDead`, and static transfer helpers `determineLiveOperandBitsAdd/Sub`.
- Dependencies: `APInt`, `KnownBits`, `AssumptionCache`, `DominatorTree`, new PM analysis class `DemandedBitsAnalysis`, and `DemandedBitsPrinterPass`.
- Integration role: consumers can ask for per-instruction or per-use liveness masks; analysis memoizes into `AliveBits`, `Visited`, and `DeadUses`.
- Risks/study notes: vector handling is lane-insensitive by design, so demandedness is conservative for vector elements. Non-integer types are accepted but treated as fully demanded, which avoids misuse but limits optimization precision.
