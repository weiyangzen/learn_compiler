# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithInitializers/LLJITWithInitializers.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithInitializers/LLJITWithInitializers.cpp`
Shows ORCv2 static constructor/destructor handling by loading IR containing `@llvm.global_ctors`, `__cxa_atexit`, and externally defined flags, then binding those flags via `absoluteSymbols` and calling `initialize` / `deinitialize` on the main `JITDylib`. Study this as the ORC-side contract for C++-style init/fini flows; risks are ABI dependence on libc/runtime conventions and the fact that behavior hinges on the embedded IR being well-formed.
