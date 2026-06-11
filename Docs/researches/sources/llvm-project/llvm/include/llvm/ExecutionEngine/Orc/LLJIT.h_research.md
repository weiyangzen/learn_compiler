# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LLJIT.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LLJIT.h`
- Purpose: high-level prebuilt ORC JIT stacks: eager `LLJIT` and lazy `LLLazyJIT`, plus their builders and platform setup helpers.
- Important symbols: `LLJIT::PlatformSupport`, module/object add/lookup/load APIs, accessors for layers/managers, `LLLazyJIT` COD-specific APIs, `LLJITBuilderState`, builder setter mixins, `LLLazyJITBuilderState`, `ExecutorNativePlatform`, and platform setup functions such as `setUpGenericLLVMIRPlatform`.
- Dependencies / integration: this is the main composition point for `ExecutionSession`, EPC, memory manager, object/IR layers, dynamic/static library generators, platform support, compile threads, and lazy call-through/stubs.
- Risks / study notes: builder state has many mutually constraining options (`EPC` vs `ExecutionSession`, compile threads, concurrent compilation, platform/process-symbol setup). Initialization/deinitialization semantics depend on `PlatformSupport`, so “works without platform” is not universal.
