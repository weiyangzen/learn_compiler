# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LazyObjectLinkingLayer.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LazyObjectLinkingLayer.h`
- Purpose: object-layer adapter that turns function symbols in object files into lazy reexports so the whole object is linked only on first function call.
- Important symbols: constructor with `ObjectLinkingLayer` and `LazyReexportsManager`, overridden `add` and `emit`, plus internal `RenamerPlugin`.
- Dependencies / integration: sits above `ObjectLinkingLayer` and `LazyReexportsManager`; unlike IR partitioning, granularity is whole object, not per-symbol partitioning.
- Risks / study notes: data references are explicitly non-lazy and force immediate linking. The comment notes object-wide linking on first callable use, so compile/link latency can shift to first call unpredictably.
