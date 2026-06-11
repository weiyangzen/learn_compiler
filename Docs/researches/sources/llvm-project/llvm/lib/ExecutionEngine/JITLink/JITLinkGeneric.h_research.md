# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkGeneric.h

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLinkGeneric.h`
- Purpose: declarations for the generic linker base/template and pruning API.
- Important symbols/config: `JITLinkerBase` owns `Ctx`, `G`, `Passes`, and in-flight allocation; `JITLinker<LinkerImpl>` provides the CRTP wrapper that calls target `applyFixup` through `fixUpBlocks`.
- Dependencies: only `JITLink.h`, but semantically this header is the contract between generic pipeline code and target-specific linker implementations.
- Integration role: every target linker class in this subset inherits `JITLinker<...>`. `fixUpBlocks` enforces that allocated sections cannot point at `NoAlloc` sections and ensures `NoAlloc` blocks get mutable graph-owned storage before fixups.
- Risks: `fixUpBlocks` asserts zero-fill blocks have only `KeepAlive` non-relocation edges; target implementations must obey pass ordering and provide `applyFixup` compatible with already-mutated graph state.
- Study notes: this file is small but establishes the runtime model: target backends do not own the pipeline, only the architecture-specific fixup semantics.
