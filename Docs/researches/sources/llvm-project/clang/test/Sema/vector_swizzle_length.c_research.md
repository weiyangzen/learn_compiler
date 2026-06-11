# Research: sources/llvm-project/clang/test/Sema/vector_swizzle_length.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/vector_swizzle_length.c`
- Purpose: smoke test that ext-vector swizzles of different lengths are accepted without pedantic diagnostics.
- Important symbols: `float8` via `ext_vector_type(8)` and swizzle members `s01234` and `xyzxy`.
- Dependencies/integration: `-x c -pedantic -verify` with `expected-no-diagnostics`; this is a narrow parser/semantic acceptance test for swizzle syntax.
- Risks/study notes: minimal file, but it locks in that numeric and named swizzles can form 5-element projections from an 8-lane vector.
