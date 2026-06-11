# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/JITLinkReentryTrampolines.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/JITLinkReentryTrampolines.h`
- Purpose: emits reentry trampolines via JITLink and exposes a helper to build a JITLink-based `LazyReexportsManager`.
- Important symbols: `EmitTrampolineFn`, `OnTrampolinesReadyFn`, static `Create`, constructor with custom emitter, `emit`, internal `TrampolineAddrScraperPlugin`, `ReentryGraphIdx`, and `createJITLinkLazyReexportsManager`.
- Dependencies / integration: depends on `ObjectLinkingLayer`, JITLink graph/symbol primitives, `ExecutorSymbolDef`, and lazy-reexports infrastructure. It is a JITLink-native replacement for older trampoline allocation schemes.
- Risks / study notes: emission is async and callback-driven; ordering around plugin installation/scraping matters. The exact symbol-address extraction behavior lives in the hidden plugin implementation.
