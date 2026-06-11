# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/lazy/toy-jit.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/lazy/toy-jit.cpp`
Single-module non-MCJIT baseline interpreter/JIT used for lazy-compilation timing comparisons, built around `TheModule`, `TheExecutionEngine`, and a per-process `FunctionPassManager`. It shares the same front-end and IR generation shape as the MCJIT versions, but integrates everything into one module, keeps stderr quiet via `MINIMAL_STDERR_OUTPUT`, and has tutorial-era fragility: global state, no object caching/module splitting, and conditional `#ifdef USE_MCJIT` remnants that are only safe because the macro is not enabled here.
