# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_linear_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_linear_messages.cpp`
- Purpose: comprehensive diagnostics test for `linear` clause syntax and semantics, including OpenMP 5.2 syntax migration.
- Important symbols: allocator handles, namespace/type fixtures (`X`, `B`, `A`, `C`, `S1`-`S5`), `test_linear_colons`, `test_template`, `test_warn`, `foomain`, and `linear_modifiers`.
- Configuration: dual `-verify` modes, including `OMP52` runs to check old-syntax deprecation and new `linear(list: [modifier,] step(...))` parsing.
- Dependencies/integration: exercises colon parsing vs `::`, allowed types, `threadprivate` rejection, modifiers `val/uval/ref`, step parsing, zero-step warning, and interaction with `allocate`.
- Risks: highly syntax-sensitive and version-sensitive; parser recovery for old/new grammar is fragile by design.
- Study notes: this is the best local reference for the 5.2 transition from `linear(modifier(list))` to modifier/step syntax on the clause.
