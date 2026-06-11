# Research: sources/llvm-project/clang/lib/Interpreter/Interpreter.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Interpreter/Interpreter.cpp`
- Purpose: owns the end-to-end incremental compilation and execution pipeline: compiler setup, action/parser creation, optional CUDA dual-parser setup, runtime prelude injection, PTU execution, symbol lookup, undo, and dynamic library loading.
- Important symbols/configuration: helper `GetCC1Arguments`, `CreateCI`, `IncrementalCompilerBuilder::{create,CreateCpp,createCuda,CreateCudaDevice,CreateCudaHost}`, `Interpreter::{create,createWithCUDA,Parse,Execute,ParseAndExecute,Undo,getSymbolAddress*}`. The `Runtimes` string injects builtin helper declarations/macros used for value materialization in REPL mode. Constructor caches initial codegen module state and eagerly executes PTUs introduced by `-include` / implicit PCH.
- Dependencies: nearly the full interpreter stack plus Clang driver/frontend/codegen/serialization, ORC JIT executor, virtual file systems, and CUDA device parser support.
- Integration role: this is the top-level orchestrator and primary API surface for embedding or running clang’s incremental interpreter.
- Risks/study notes: host/device CUDA flow shares PTU storage and depends on generating fatbinaries before host parse. Undo removes JIT modules and AST lookup state but not all allocated AST memory. The runtime prelude is hard-coded source text because resource-dir based headers are not used here.
