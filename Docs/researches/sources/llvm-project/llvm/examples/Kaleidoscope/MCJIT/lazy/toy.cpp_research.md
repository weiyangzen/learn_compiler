# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/lazy/toy.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/lazy/toy.cpp`
MCJIT variant focused on lazy-ish per-module compilation: each function definition closes the current module before codegen so later `getPointerToFunction`/`getPointerToNamedFunction` can compile only the needed module through `EngineMap` and `compileModule`. It depends on MCJIT/`SectionMemoryManager` and reuses the same parser/codegen as the other toy implementations, but still has raw-pointer ownership, manual module splitting semantics, and a visible sanitized-name inconsistency in `PrototypeAST::Codegen` (`getFunction(Name)` vs `FnName`).
