# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_safelen_messages.cpp

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_safelen_messages.cpp`
- Purpose: Sema test for `safelen(...)` clause parsing and constant-expression validation on `taskloop simd`.
- Important coverage: malformed syntax, integral constant expression enforcement, positivity requirement, duplicate `safelen`, non-value names, type-invalid constant expressions, and template-instantiated negative/zero cases via `N` and `ST`.
- Key symbols: templated `tmain<T,S,N,ST>` exercises dependent constant expressions; `main` covers non-dependent expressions and nested parse-recovery failure with `safelen(safelen(tmain(...`.
- Dependencies: parser/Sema only, with C++98 vs newer constant-expression differences reflected in expectations.
- Integration role: Pins one SIMD-specific safety clause that directly constrains vector dependence assumptions on taskloop-simd loops.
- Risks/study notes: This file is mostly about constant-expression diagnostics rather than OpenMP-specific runtime behavior. It is a good reference when modifying constant folding or clause expression classification.
