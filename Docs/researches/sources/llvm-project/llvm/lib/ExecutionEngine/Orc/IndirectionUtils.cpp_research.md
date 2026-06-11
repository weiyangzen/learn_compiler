# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/IndirectionUtils.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/IndirectionUtils.cpp`
Contains the in-process indirection toolbox: compile callbacks, local trampoline/indirect-stub manager factories, IR helpers for building callable stubs, symbol-linkage promotion, declaration cloning, and a relocation-repair pass for self-referential function pointers. Important symbols include `CompileCallbackMaterializationUnit`, `JITCompileCallbackManager`, `createLocalCompileCallbackManager`, `createLocalIndirectStubsManagerBuilder`, `makeStub`, `SymbolLinkagePromoter`, and `addFunctionPointerRelocationsToCurrentSymbol`; dependencies include Orc ABI support and x86_64 disassembly/analysis for the relocation fixup helper. Integration role is shared lazy-call/callthrough plumbing; notable risk is architecture asymmetry, since the function-pointer-relocation repair is effectively x86_64-only here and other targets rely on existing relocations.
