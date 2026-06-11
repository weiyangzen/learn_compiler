# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/toy-jit.cpp

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/toy-jit.cpp`
- Purpose: legacy JIT-oriented Kaleidoscope driver used for timing comparisons against the MCJIT variant. It can optionally preload definitions from an LLVM IR file.
- Important symbols: command-line option `-input-IR`; raw-pointer AST classes and parser; `TheExecutionEngine`, `TheModule`, `TheFPM`; `parseInputIR()` uses `ParseIRFile`; `HandleTopLevelExpression()` obtains native function pointers with `ExecutionEngine::getPointerToFunction`.
- Dependencies/config: uses the older `ExecutionEngine`/legacy pass-manager APIs, `IRReader`, and a classic scalar optimizer pipeline with alias analysis, mem2reg, instruction combining, reassociation, GVN, and CFG simplification.
- Integration role: serves as the non-MCJIT baseline in the cached benchmarking setup. It accepts extra precompiled IR but otherwise JITs directly from the current module.
- Risks/study notes: unlike the chapter code, this version still supports `/` and uses older LLVM APIs (`CreateLoad(V, ...)`, raw `new`, raw `Module*`). Under `#ifdef USE_MCJIT`, `UnaryExprAST::Codegen()` references symbols not declared in this file (`TheHelper`, `MakeLegalFunctionName`), so that build mode would be fragile unless additional compile-time wiring exists elsewhere. AST ownership is manual and leaks by design in this sample.
