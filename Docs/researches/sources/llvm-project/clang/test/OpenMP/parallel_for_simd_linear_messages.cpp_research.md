# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_linear_messages.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_linear_messages.cpp`
- Purpose: diagnostics for `linear(...)`, including colon parsing, type constraints, zero-step warnings, threadprivate rejection, and OpenMP 5.2 `step(...)` syntax.
- Important symbols: namespace `X`, `struct B`, globals `z/C1/C2`, `test_linear_colons`, templates `test_template` and `test_warn`, threadprivate `h`, template `foomain`, and `main`.
- Configuration: base runs plus OMP 5.2 runs guarded by `OMP52`; both full OpenMP and simd-only.
- Dependencies/integration: exercises parser disambiguation for `:` versus `::`, linear step constant-expression handling, pointer/integral type checks, and newer step-size syntax normalization.
- Risks: name-lookup recovery and OMP52 syntax support are both sensitive; a parser tweak can cascade into many expected-error shifts.
- Study notes: strong reference for how `linear` differs from `aligned`: linear variables must be integral or pointer typed, and zero step is only warned about, not always rejected.
