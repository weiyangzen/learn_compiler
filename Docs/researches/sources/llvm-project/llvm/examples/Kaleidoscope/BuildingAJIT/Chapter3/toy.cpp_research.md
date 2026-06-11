# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter3/toy.cpp

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter3/toy.cpp`
Front-end is effectively unchanged from prior BuildingAJIT chapters, but execution now targets the compile-on-demand `KaleidoscopeJIT`. It still lexes/parses the richer language (`if`, `for`, `var`, user operators) and emits LLVM IR eagerly per function. Integration role: a stable language surface used to demonstrate JIT policy changes only; `HandleDefinition` still codegens whole functions before handing modules to the JIT. Study note: because AST-to-IR remains eager here, “lazy” refers to ORC body compilation/materialization, not deferred parsing or semantic analysis.
