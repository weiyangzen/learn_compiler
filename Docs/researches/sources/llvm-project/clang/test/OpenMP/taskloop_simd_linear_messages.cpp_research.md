# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_linear_messages.cpp

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_linear_messages.cpp`
- Purpose: Sema test for `linear` clause parsing and semantics on `taskloop simd`, including OpenMP 5.2 syntax updates.
- Important coverage: uninitialized step warnings, name parsing around `:` vs `::`, integral/pointer type requirements, old `linear-modifier(list)` syntax deprecation in OMP 5.2, new `linear(list: modifier, step(...))` validation, duplicate modifiers/steps, and threadprivate rejection.
- Key symbols: `test_linear_colons()` targets parser ambiguities; `test_template` checks template-instantiated type validation; `test_warn<0>()` triggers zero-step warning; `linear_modifiers()` isolates `val/uval/ref` handling for references.
- Dependencies: version-gated diagnostics and OpenMP parser/Sema only.
- Integration role: Protects the parser and clause-builder for one of the more syntax-heavy taskloop-simd clauses, especially around OMP 5.2 migration.
- Risks/study notes: This is highly sensitive to parser recovery wording. The colon/qualified-name cases are especially useful when changing tokenization or clause parsing because they cover multiple ambiguous forms that can easily regress.
