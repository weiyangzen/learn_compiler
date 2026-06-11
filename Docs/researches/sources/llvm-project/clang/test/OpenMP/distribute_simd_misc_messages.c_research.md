# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_misc_messages.c

Source group: `group-005866-89862fea7241`
Grouped report: `Docs/researches/groups/group-005866-89862fea7241_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_misc_messages.c`
- Purpose: negative and compatibility test for `#pragma omp distribute simd` parsing/semantics across OpenMP 4.5, 5.0, 5.1/default, and 6.0, under both `-fopenmp` and `-fopenmp-simd`.
- Important configuration: `// RUN:` lines drive `%clang_cc1` with `-verify` prefix sets such as `omp45`, `omp50`, `omp60`, `omp-clause`, and version-scoped “temporal” prefixes. `-Wuninitialized` is also part of coverage.
- Important symbols: small focused functions like `xxx`, `test_no_clause`, `test_branch_protected_scope`, `test_safelen`, `test_simdlen`, `test_collapse`, `test_linear`, `test_aligned`, `test_private`, `test_reduction`, `linear_modifiers`, and `test_nontemporal`. `extern int foo(void);` is used to force non-ICE errors.
- Dependencies/integration: this file is tightly coupled to Clang’s OpenMP parser and semantic diagnostics. It checks directive placement (`target` + `teams` context), loop-form requirements, clause syntax, integer-constant-expression enforcement, clause interactions (`simdlen` vs `safelen`), and version-gated features like `nontemporal` and `order`.
- Risks/regression targets: branch-protected scope rules (`goto`, `return`, label visibility), duplicate/conflicting clauses, loop-variable restrictions inside collapsed/reduction regions, and deprecated linear-modifier syntax in OpenMP 6.0. The lone `xxpected-error` comment near `safelen(4)` stands out as a probable intentionally disabled expectation or typo that could hide a regression if not noticed.
- Study notes: this is a broad semantic matrix rather than a runtime test. It is useful for understanding which diagnostics are parser-level (`expected '('`, `expected ')'`) versus OpenMP semantic checks (`strictly positive integer`, `threadprivate`, `cannot contain more than one 'order' clause`, nested constructs forbidden in SIMD regions).
