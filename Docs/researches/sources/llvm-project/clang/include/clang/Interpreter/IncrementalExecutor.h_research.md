# Research: sources/llvm-project/clang/include/clang/Interpreter/IncrementalExecutor.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Interpreter/IncrementalExecutor.h`
- Purpose: abstraction and builder for incremental/JIT execution backends used by the interpreter.
- Important symbols/configuration: `IncrementalExecutorBuilder` holds out-of-process execution flags, executor path/connect string, shared-memory/slab size, ORC runtime path, custom fork callback, optional code model, optional externally supplied executor/JIT builder, and `create()`. `IncrementalExecutor` defines module add/remove, ctor running, cleanup, symbol lookup, and dynamic-library loading.
- Dependencies/integration/risk/study notes: this is the runtime half of the interpreter, layered over LLVM ORC JIT types. The builder’s many execution-mode knobs show the design supports both in-process and remote execution, which is the main architectural point to study.
