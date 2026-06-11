# Research: sources/llvm-project/clang/include/clang/Interpreter/Interpreter.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Interpreter/Interpreter.h`
- Purpose: high-level incremental compilation and execution API, including optional CUDA dual-compiler support.
- Important symbols/configuration: `IncrementalCompilerBuilder` creates preconfigured `CompilerInstance`s for C++/CUDA; `Interpreter` owns thread-safe LLVM context, incremental actions/parsers/executor, PTU list, compiler instances, and value-printing support. Public APIs include `Parse`, `Execute`, `ParseAndExecute`, `Undo`, `LoadDynamicLibrary`, and symbol lookup by `GlobalDecl`, IR name, or linker name.
- Dependencies/integration/risk/study notes: integrates frontend compilation state, parser transactions, JIT execution, and `Value` transport. Undo and destructor-compilation support show this is more than a one-shot REPL wrapper; object lifetime across incremental units is a core study area.
