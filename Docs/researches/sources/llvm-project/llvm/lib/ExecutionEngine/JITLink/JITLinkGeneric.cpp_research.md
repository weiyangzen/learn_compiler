# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkGeneric.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkGeneric.cpp`
- Purpose: implementation of the generic four-phase linker pipeline and graph pruning.
- Important symbols/config: `JITLinkerBase::linkPhase1..4` define pass ordering: pre-prune, prune, post-prune, allocation, post-allocation, symbol resolution, pre-fixup, fixups, post-fixup, finalize. `prune` performs liveness propagation over defined-symbol roots and block edges.
- Dependencies: `JITLinkContext`, `JITLinkMemoryManager`, `LinkGraphPassList`, `AsyncLookupResult`, plus linker-impl-provided `fixUpBlocks`.
- Integration role: all target-specific linkers inherit this flow via `JITLinker<LinkerImpl>`. This file is where async memory allocation and async symbol lookup are sequenced.
- Risks: `abandonAllocAndBailOut` asserts allocation already exists, so failures before allocation must take different paths; unresolved weak externals are tolerated, non-weak are asserted to have resolved; empty/no-alloc graphs bypass allocation entirely.
- Study notes: this is the best file for understanding pass timing. Many target files rely on very specific slots (`PostPrunePasses`, `PostAllocationPasses`, `PreFixupPasses`) defined here.
