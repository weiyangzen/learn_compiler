# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_collapse_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_collapse_messages.cpp`
- Purpose: parser/Sema diagnostics for `collapse(...)` on `parallel masked taskloop simd`.
- Important symbols: `tmain<T,S,N,ST>`, `foobool`, forward-declared `S1`, and `main`; cases cover missing parens, non-ICE arguments, zero/negative values, duplicate clauses, too few associated loops, and malformed expressions.
- Configuration: tested across default, C++98, and C++11, with both `-fopenmp` and `-fopenmp-simd`.
- Dependencies/integration: exercises canonical-loop counting and constant-expression validation in OpenMP Sema, including template instantiation notes.
- Risks: expected loop-count diagnostics are tied to parser recovery; changes in how many loops Clang considers “associated” will move failures.
- Study notes: `collapse` here must be a strictly positive ICE and directly changes the required number of immediately following `for` loops.
