# Research: sources/llvm-project/llvm/include/llvm/Analysis/InterestingMemoryOperand.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/InterestingMemoryOperand.h`
- Purpose: compact data carrier describing a memory operand discovered during analysis/instrumentation.
- Important symbols: `InterestingMemoryOperand` fields `PtrUse`, `IsWrite`, `OpType`, `TypeStoreSize`, `Alignment`, optional mask/EVL/stride/byte-offset fields; helpers `getInsn()` and `getPtr()`.
- Dependencies: `Instruction`, `DataLayout`, `TypeSize`, alignment types.
- Integration role: packages the essential facts about loads/stores and vector-predicated/strided variants for consumers that scan memory operations.
- Risks: stores raw pointers into IR (`Use*`, `Value*`); IR mutation can invalidate them. `TypeStoreSize` is computed from `OpType` at construction, so later type changes are not reflected.
- Study notes: support for masked, VP, strided, and indexed accesses is explicit in the fields, which is relevant for vectorization and sanitizer-style analyses.
