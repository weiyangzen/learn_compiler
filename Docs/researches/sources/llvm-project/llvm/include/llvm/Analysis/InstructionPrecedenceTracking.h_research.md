# Research: sources/llvm-project/llvm/include/llvm/Analysis/InstructionPrecedenceTracking.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/InstructionPrecedenceTracking.h`
- Purpose: cacheable framework for tracking the first “special” instruction in a basic block and answering dominance-like precedence queries within the same block.
- Important symbols: base `InstructionPrecedenceTracking` with cache `FirstSpecialInsts`, mutation hooks `insertInstructionTo`, `removeInstruction`, `removeUsersOf`, `clear`; subclasses `ImplicitControlFlowTracking` and `MemoryWriteTracking`.
- Dependencies: `DenseMap`, `BasicBlock`, `Instruction`; debug-only validation hooks enforce cache discipline.
- Integration role: supports transforms that need cheap checks such as “is there any implicit control flow before this instruction?” or “does a memory write precede this instruction in-block?”.
- Risks: correctness depends on explicit invalidation/update on IR mutation; stale caches are a primary hazard. Queries are only about the first special instruction in the same block, not full CFG dominance.
- Study notes: subclass responsibility is just `isSpecialInstruction`; the base class handles caching and incremental maintenance.
