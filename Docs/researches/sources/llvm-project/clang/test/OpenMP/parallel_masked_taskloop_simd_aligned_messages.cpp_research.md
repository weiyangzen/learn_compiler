# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_aligned_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_aligned_messages.cpp`
- Purpose: negative/edge-case Sema coverage for `#pragma omp parallel masked taskloop simd aligned(...)` under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols: `B`, `X::x`, global `z`, `C1/C2`, templates `test_template` and `test_warn`, plus `foomain`/`main` that exercise namespace qualifiers, references, templates, incomplete types, `threadprivate`, and non-power-of-two alignment.
- Configuration: `// RUN:` lines use `-verify` so `expected-error`, `expected-warning`, and `expected-note` are the oracle; `-Wuninitialized` also validates capture/use diagnostics.
- Dependencies/integration: relies on Clang OpenMP parser/Sema handling of `aligned` clause expression parsing, constant-expression checks, allowed item categories, and template instantiation diagnostics.
- Risks: highly coupled to exact diagnostic wording and to nuanced parsing of `:` vs `::`; duplicate/error-stacked cases can become brittle when parser recovery changes.
- Study notes: useful as a map of what `aligned` accepts here: pointer/array-like items only, positive integral alignment, power-of-two warning path, and no function calls/type names as list items.
