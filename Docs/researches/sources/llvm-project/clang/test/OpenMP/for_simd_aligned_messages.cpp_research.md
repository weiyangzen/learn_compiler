# Research: sources/llvm-project/clang/test/OpenMP/for_simd_aligned_messages.cpp

Source group: `group-005872-e7e3e4943a18`
Grouped report: `Docs/researches/groups/group-005872-e7e3e4943a18_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_simd_aligned_messages.cpp`
Purpose: negative semantic coverage for `aligned(...)` on `omp for simd`, with emphasis on clause parsing, name lookup with `::`, acceptable operand categories, and alignment-expression validity.

Important symbols/configuration: `test_aligned_colons` stresses ambiguity between clause colon separators and C++ nested-name specifiers. `test_template` and `test_warn` verify strictly-positive alignment requirements from template parameters. `foomain` and `main` cover pointer/reference acceptance, power-of-two warnings, and invalid scalar/class operands.

Dependencies: C++ name lookup, integral constant-expression evaluation, OpenMP simd clause semantics, template instantiation, and `-verify`. Types `S1`..`S5`, `B`, namespace `X`, globals `z`, `C1`, `C2` provide operand variety.

Integration role: validates that `aligned` accepts arrays/pointers/references to them, rejects arbitrary objects/scalars, diagnoses malformed scope resolution, and warns when alignment is not a power of two instead of hard-failing.

Risks: parser diagnostics around `:` vs `::` are fragile and frontend-specific. Some comments note possible ambiguity in expected behavior (`FIXME: Should argc really be a pointer?`), so future standards or parser changes may shift these results.

Study notes: the main semantic split is “what may be aligned” versus “what may specify the alignment amount.” Also note that non-power-of-two values are warnings, while non-positive values are errors.
