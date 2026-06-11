# Research: sources/llvm-project/clang/test/OpenMP/task_firstprivate_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_firstprivate_messages.cpp`
- Purpose: Sema diagnostics for `task firstprivate(...)`, including parse failures, incomplete/const/threadprivate/static-member cases, constructor accessibility, uninitialized warnings, and allocator clause interaction.
- Important configuration: run under both `-fopenmp` and `-fopenmp-simd`; allocator handles are declared locally to drive `allocate(...)` diagnostics.
- Symbols/dependencies: templated `S<T>` constructor with `default(none)`, forward-declared `S1`, classes `S2`-`S5`, threadprivate globals `h` and `A::x`, and local references/arrays/statics.
- Integration role: validates firstprivate legality rules and interactions with predetermined sharing attributes and object copy semantics.
- Risks/study notes: constructor-access errors are intentionally repeated many times; this file is a compact checklist of what counts as copyable and firstprivatizable in task regions.
