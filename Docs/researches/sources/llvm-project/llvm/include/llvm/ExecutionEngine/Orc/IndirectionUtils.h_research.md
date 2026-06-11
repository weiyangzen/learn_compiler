# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IndirectionUtils.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IndirectionUtils.h`
- Purpose: local-process support for trampolines, compile callbacks, indirect stubs, symbol redirection, and helper IR transformations used by lazy compilation.
- Important symbols: `TrampolinePool`, `LocalTrampolinePool`, `JITCompileCallbackManager`, `LocalJITCompileCallbackManager`, `IndirectStubsManager`, `LocalIndirectStubsManager`, factory helpers, `createIRTypedAddress`, `createImplPointer`, `makeStub`, `SymbolLinkagePromoter`, cloning helpers, `addFunctionPointerRelocationsToCurrentSymbol`.
- Dependencies / integration: combines target ABI writers from `OrcABISupport.h`, `ExecutionSession`, `RedirectableSymbolManager`, IR cloning/mapping, and JITLink relocation patch-up. This is foundational for `LazyReexports` and `LLLazyJIT`.
- Risks / study notes: many APIs are local-only and architecture-dependent. The “best effort” relocation repair utility explicitly warns about silent failure, which is important if studying correctness of stub-based interposition.
