# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LLJIT.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LLJIT.cpp`
This is the top-level ORC JIT assembly file: it builds `ExecutionSession`, memory manager, dylib manager, object/IR layers, process symbol JITDylib, platform support, and main JITDylib; it also contains generic LLVM-IR platform support, ORC runtime platform hookup, and `LLLazyJIT` assembly. Major components are `GenericLLVMIRPlatformSupport`, `GlobalCtorDtorScraper`, `ORCPlatformSupport`, `LLJITBuilderState::prepareForConstruction`, `LLJIT` ctor helpers, `ExecutorNativePlatform`, `setUpGenericLLVMIRPlatform`, and `LLLazyJIT`; dependencies span COFF/ELF/MachO platforms, EPC-backed dylib search, EH/unwind plugins, and compile-on-demand utilities. Integration role is central orchestration; key risks/study points are the amount of conditional behavior hidden in builder defaults (JITLink selection, concurrent compilation, process-symbol linkage, platform selection), and the fact that init/deinit semantics differ substantially between generic IR platform support and native ORC runtime platform support.
