# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_lastprivate_messages.cpp

Source group: `group-005865-91906d70b2f6`
Grouped report: `Docs/researches/groups/group-005865-91906d70b2f6_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_lastprivate_messages.cpp`
Purpose: semantic and parser diagnostic test for `lastprivate` on `distribute simd`, covering OpenMP 4.5 vs 5.0 and both full OpenMP and `-fopenmp-simd`.

Important symbols/configuration:
- `S1`..`S6` model incomplete types, const objects, mutable fields, inaccessible ctors, inaccessible assignment, and non-trivial copyability.
- `h` and `A::x` are `threadprivate`; `B::x` re-exports the latter through a namespace alias path.
- `foomain<I, C>` and `main()` duplicate most cases in template and non-template contexts.
- `expected-error`, `expected-warning`, and version-specific prefixes (`omp45`, `omp50`) encode the contract.

Dependencies/integration role:
- Tests Clang’s OpenMP clause parser: missing parentheses, empty clauses, malformed modifier syntax, non-variable expressions.
- Tests semantic checks for forbidden `lastprivate` operands: incomplete types, const objects, static shared data members, threadprivate variables, variables already `private`/`firstprivate`, and loop iteration variables.
- Also checks target-offload mapping warnings for non-trivially copyable types.

Risks:
- Diagnostics depend on exact wording and note locations, so parser/semantic refactors can break the test without changing behavior.
- Several cases rely on C++ access control and const semantics rather than OpenMP alone, so changes in overload resolution or implicit special member rules can shift emitted diagnostics.
- OpenMP version split is intentional: loop-index `lastprivate` is annotated as an OpenMP 4.5-only error here.

Study notes:
- `const S2` is allowed further than plain const scalars because it has a `mutable` member, while `const S3`/`const int` are rejected.
- Array cases (`ba`, `ca`, `da`) are useful for seeing elementwise const/copyability rules.
- Template instantiation notes at the end ensure these checks also fire after substitution, not only in non-dependent code.
