# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_threads_messages.cpp

Source group: `group-006004-43f26da5ae94`
Grouped report: `Docs/researches/groups/group-006004-43f26da5ae94_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_threads_messages.cpp`

- Purpose: Frontend diagnostics test for malformed or semantically invalid `num_threads` clauses on `teams distribute parallel for simd`. It covers both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/configuration: `foo()`, `foobool(int)`, forward-declared `struct S1`, and `template <class T, typename S, int N> T tmain(...)`. The file uses `// expected-error`, `// expected-warning`, and `// expected-note` annotations to lock parser/sema behavior.
- Dependencies: Clang’s verification mode (`-verify`), OpenMP parsing/sema, and template instantiation diagnostics. No runtime ABI is involved here; this is purely compiler-diagnostic coverage.
- Integration role: It protects the user-facing rules for `num_threads`: required parentheses, non-empty expression, integral/unscoped-enum type, single occurrence per directive, and strictly positive integer values. It also checks declaration/instantiation notes for dependent contexts.
- Risks: Diagnostic tests are wording-sensitive and duplicated across template and non-template contexts, so parser or note-location changes can cause churn. Some cases intentionally stack multiple diagnostics on one line, which makes maintenance noisier.
- Study notes: The template half is important because it distinguishes immediate parse errors from dependent semantic checks. `num_threads(argc)` is the accepted baseline; failures include missing parens, `char *` expressions, duplicate `num_threads` clauses, type names used as values (`S`, `S1`), and non-positive constants (`-5`, `N` when instantiated as `-1`).
