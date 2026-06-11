# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiMemAluCombiner.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiMemAluCombiner.cpp`
Purpose: post-PEI machine pass that fuses simple base-update ALU ops with load/store instructions into Lanai pre/post-indexed memory forms. Important symbols: `DisableMemAluCombiner`, `mergedOpcode`, `isNonVolatileMemoryOp`, `mergedAluCode`, `findClosestSuitableAluInstr`, `insertMergedInstruction`, `combineMemAluInBasicBlock`. Dependencies/integration: runs in `addPreSched2`, depends on concrete opcodes from `LanaiInstrInfo.td`, `LPAC` ALU encoding helpers, and assumes no virtual registers. Risks/study notes: matching is purely local and conservative; it skips volatile/atomic accesses and blocks on intervening base/offset uses, but still rewrites instruction ordering around memory so alias/scheduling assumptions must remain valid.
