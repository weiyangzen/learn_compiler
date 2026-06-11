# Research: sources/llvm-project/llvm/examples/Fibonacci/CMakeLists.txt

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/Fibonacci/CMakeLists.txt`
Purpose: build definition for the recursive Fibonacci JIT example. Important configuration: links `Core`, `ExecutionEngine`, `Interpreter`, `MC`, `MCJIT`, `Support`, `nativecodegen`; target via `add_llvm_example(Fibonacci ...)`. Dependencies: legacy execution engine stack. Integration role: enables a tiny self-contained JIT sample. Risks: same legacy API caveats as other `ExecutionEngine` examples. Study notes: components reflect recursive function IR construction plus MCJIT execution.
