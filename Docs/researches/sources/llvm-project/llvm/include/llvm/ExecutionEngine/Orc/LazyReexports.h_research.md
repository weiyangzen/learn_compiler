# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LazyReexports.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LazyReexports.h`
- Purpose: complete lazy-callthrough / lazy-reexport infrastructure for ORC, including trampoline management, reexport materialization, runtime-backed manager, and speculative prefetch listener.
- Important symbols: `LazyCallThroughManager`, `LocalLazyCallThroughManager`, `createLocalLazyCallThroughManager`, `LazyReexportsMaterializationUnit`, `LazyReexportsManager` with `Listener`, inline `lazyReexports(...)` helpers, and `SimpleLazyReexportsSpeculator`.
- Dependencies / integration: composes `ExecutionSession`, `TrampolinePool`, `RedirectableSymbolManager`, `JITDylib`, speculation support, and resource tracking. This is the core lazy-compilation dispatch layer used by `LLLazyJIT`.
- Risks / study notes: state is keyed by trampoline addresses and resource keys, so removal/transfer correctness matters. Listener callbacks occur both under and outside the session lock; the comments explicitly warn about stale reexport notifications.
