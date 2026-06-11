# Research: sources/llvm-project/clang/test/OpenMP/parallel_copyin_messages.cpp

Source group: `group-005894-1ab10b6c8690`
Grouped report: `Docs/researches/groups/group-005894-1ab10b6c8690_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_copyin_messages.cpp`
Purpose: Sema diagnostics test for malformed or semantically invalid `copyin` clauses in C++.

Important symbols/configuration:
- `RUN` lines cover both `-fopenmp` and `-fopenmp-simd`.
- Type fixtures model copy-assignment accessibility and validity:
  - `S2`, `S3` have accessible assignment.
  - `S4`, `S5` intentionally make assignment unusable/private.
  - `ST<T>::s` is a static template member, not marked `threadprivate`.
- Namespace alias case: `A::x` is `threadprivate`, `B::x` re-exports it.

Dependencies/integration role:
- Exercises parser and semantic checks for `copyin`.
- Confirms that valid `copyin` operands must name `threadprivate` variables and must be assignable.
- Also checks name lookup behavior across `using` declarations and namespaces.

Risks:
- Diagnostic spelling and note locations are intentionally fixed; these tests break on wording changes.
- No runtime behavior is covered; only parsing and semantic rejection/acceptance.

Study notes:
- The accepted case `copyin(B::x)` is important: aliasing a `threadprivate` entity preserves validity.
- The rejected cases separate parse errors, “not a variable name”, “not threadprivate”, and inaccessible `operator=` failures.
