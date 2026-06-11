# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_aligned_messages.cpp

Source group: `group-005955-d6f6a34018fa`
Grouped report: `Docs/researches/groups/group-005955-d6f6a34018fa_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_aligned_messages.cpp`
Purpose: broad diagnostic test for `aligned(...)` on `target teams distribute parallel for simd`, covering parser corner cases, type constraints, positive-integer alignment requirements, template-dependent values, and namespace/class-qualified names.

Important symbols/configuration:
- `// RUN:` uses C++11 mode, `-verify`, and both `-fopenmp` / `-fopenmp-simd`.
- `struct B`, `namespace X`, global `int **z`, and constants `C1/C2` probe qualified names and nested-name parsing.
- `test_aligned_colons(int *&rp)` targets colon handling, alignment expressions, and pointer/reference operand legality.
- `template<int L, class T, class N> test_template(...)` and `template<int LEN> test_warn()` exercise dependent non-positive alignment values.
- `foomain(I argc, C **argv)` mixes dependent types, references, locals, nested `omp parallel`, and non-constant reference `j` as an alignment expression.
- Forward-declared `S1`, classes `S2`-`S5`, and threadprivate `S3 h` probe invalid operand categories.

Dependencies:
- Depends on Clang OpenMP parsing/Sema and `-verify`.
- Also depends on constant-expression rules from C++11 for alignment expressions and reference initialization notes.

Integration role:
- Protects the frontend’s handling of `aligned` in the most feature-rich combined directive variant (`target teams distribute parallel for simd`).
- Combines parser recovery, semantic typing, constexpr checks, template instantiation, and warning paths in one file.

Risks:
- Some expectations hinge on exact parser interpretation of `:` versus `::`; parser refactors can change recovery wording.
- Warning expectations for non-power-of-two alignment and error expectations for non-positive values are easy to regress if validation order changes.
- There is a visible `FIXME` questioning one case, signaling known ambiguity in current behavior.

Study notes:
- Accepted baseline cases include pointer variables and default `aligned(f)` without explicit alignment.
- Rejected operand categories include plain integers, class objects, threadprivate non-pointers, type names, and subscript expressions where a variable name is required.
- Distinguishes two classes of alignment issues: invalid list item type versus invalid alignment expression.
- Template instantiations in `main` intentionally trigger negative and zero alignment diagnostics.
