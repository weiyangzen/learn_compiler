# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/COFF.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/COFF.h`
- Purpose: generic COFF frontend for JITLink. Important symbols are `createLinkGraphFromCOFFObject`, `link_COFF`, and `GetImageBaseSymbol`.
- Dependencies / integration: converts a COFF relocatable object into a `LinkGraph` and dispatches linking through `JITLinkContext`; `GetImageBaseSymbol` caches `__ImageBase` lookup. Risks and study notes: graph lifetime depends on caller-owned `MemoryBufferRef`, and cached symbol lookup must be reset if graph state changes.
