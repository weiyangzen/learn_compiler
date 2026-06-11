# Research: sources/llvm-project/clang/test/OpenMP/task_private_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_private_messages.cpp`
- Purpose: Sema diagnostics for `task private(...)`, including parse errors, incomplete/const/static/threadprivate cases, constructor accessibility, sharing conflicts, and allocator warnings.
- Important configuration: allocator handle declarations are local so `allocate(...)` errors/warnings are self-contained; run under `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: forward-declared `S1`, classes `S2`-`S5`, threadprivate globals `threadvar` and `A::x`, VLA parameter `b[n]`, local refs/statics.
- Integration role: validates what objects may be privatized in a task and how private conflicts with `shared` / `firstprivate`.
- Risks/study notes: complements `task_firstprivate_messages.cpp`; the key semantic distinction is const-object and default-construction legality.
