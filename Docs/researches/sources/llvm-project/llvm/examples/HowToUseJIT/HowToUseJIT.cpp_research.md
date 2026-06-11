# Research: sources/llvm-project/llvm/examples/HowToUseJIT/HowToUseJIT.cpp

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/HowToUseJIT/HowToUseJIT.cpp`
Purpose: tutorial example creating `add1` and `foo` IR functions, then running `foo` via `ExecutionEngine`. Important symbols: direct `Function::Create`, `BasicBlock::Create`, `IRBuilder`, `EngineBuilder`, `runFunction`. Dependencies: legacy JIT, native target asm printer, LLVM IR construction APIs. Integration role: small pedagogical example of building and calling generated code entirely in memory. Risks: deprecated JIT path, minimal error handling, manual engine deletion. Study notes: concise example of moving from IRBuilder-generated IR to execution.
