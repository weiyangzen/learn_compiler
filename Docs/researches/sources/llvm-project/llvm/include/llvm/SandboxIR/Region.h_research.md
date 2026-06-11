# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Region.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Region.h`
Purpose: represents a transformation region for SandboxIR vectorization-style workflows, grouping newly created instructions plus optional auxiliary instruction sequence.

Important symbols/configuration: `Region` stores `SetVector<Instruction *> Insts`, `SmallVector<Instruction *> Aux`, metadata markers `MDKind = "sandboxvec"`, `RegionStr = "sandboxregion"`, `AuxMDKind = "sandboxaux"`, and callback IDs for context create/erase hooks. `createRegionsFromMD` reconstructs regions from instruction metadata.

Dependencies: depends on SandboxIR `BasicBlock`, `Function`, `Instruction`, `Context`, LLVM metadata types, `SetVector`, and `iterator_range`.

Integration role: Region is the unit of horizontal transformation and rollback/profitability evaluation, especially for vectorization passes. Metadata marking is the persistence mechanism across IR materialization.

Risks: region membership is represented by LLVM metadata, so stale or partially written metadata can break reconstruction. `Aux` handling is order-sensitive and debug builds assert against gaps. Ownership semantics are nontrivial: aux instructions are tagged as members but may not count toward region-local cost accounting, per comments.

Study notes: separate the “membership set” (`Insts`) from the ordered “auxiliary sequence” (`Aux`). The template `createRegionsFromMD` is the key restoration path.
