# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ObjectLinkingLayer.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ObjectLinkingLayer.h`
- Purpose: JITLink-based `ObjectLayer` for relocatable object files.
- Important symbols: constructors, `setReturnObjectBuffer`, inherited `add`/`emit`, and object-buffer `emit` override.
- Dependencies / integration: combines `ObjectLayer` with `LinkGraphLinkingLayer`; this is the standard object base layer under `LLJIT` and several higher-level adapters.
- Risks / study notes: return-buffer plumbing changes ownership semantics after linking; callers relying on object retention need this hook. Otherwise most behavior is inherited from `LinkGraphLinkingLayer`.
