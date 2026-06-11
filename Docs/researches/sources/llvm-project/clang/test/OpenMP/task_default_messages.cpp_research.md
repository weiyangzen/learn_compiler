# Research: sources/llvm-project/clang/test/OpenMP/task_default_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_default_messages.cpp`
- Purpose: negative Sema coverage for `#pragma omp task default(...)`, including parse errors, duplicate clauses, and explicit data-sharing enforcement under `default(none)` and OpenMP 5.1 `default(firstprivate|private)`.
- Important configuration: runs under both `-fopenmp` and `-fopenmp-simd`, plus explicit `-fopenmp-version=50`; `OMP51` gates the newer `default(firstprivate)` / `default(private)` checks.
- Symbols/dependencies: `x` and anonymous-namespace `y` are static storage probes; `argc` is the canonical local variable used to trigger data-sharing diagnostics.
- Integration role: validates task-clause parsing and version-gated semantics in Clang’s OpenMP front end, especially interaction between nested task regions and default data-sharing rules.
- Risks/study notes: expected text is wording-sensitive; the 5.1 branch is useful when tracing how Clang treats static variables under task defaults versus lexical nesting.
