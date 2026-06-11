# Research: sources/llvm-project/llvm/examples/Fibonacci/fibonacci.cpp

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/Fibonacci/fibonacci.cpp`
Purpose: builds a recursive `fib(int)` function in LLVM IR and executes it with the legacy JIT. Important symbols: `CreateFibFunction`, direct construction of `ICmpInst`, `CondBrInst`, recursive `CallInst`s, `EngineBuilder`, `runFunction`. Dependencies: LLVM IR APIs, verifier, target init, `ExecutionEngine`/MCJIT. Integration role: simplest nontrivial JIT example showing control flow and self-recursion in generated IR. Risks: no optimization, exponential runtime for larger inputs, and uses older JIT APIs/manual engine ownership. Study notes: good starter for understanding raw IR object creation without `IRBuilder`.
