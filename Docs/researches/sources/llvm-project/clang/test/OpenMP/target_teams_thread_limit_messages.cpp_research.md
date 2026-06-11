# Research: sources/llvm-project/clang/test/OpenMP/target_teams_thread_limit_messages.cpp

Source group: `group-005977-44f596d6aec3`
Grouped report: `Docs/researches/groups/group-005977-44f596d6aec3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_thread_limit_messages.cpp`
This is a parser/sema diagnostic test for `target teams thread_limit`. It exercises valid and invalid clause spellings, expression categories, positivity rules, duplicate clauses, and template-dependent forms.

Important symbols and configuration:
- `tmain<T, C>` is the main template testbed.
- `S1` is only forward-declared to provoke “does not refer to a value”.
- `C` is used as a valid non-type template argument in `thread_limit(C)`.
- `T` is intentionally invalid in `thread_limit(T)` because it is a type, not a value.
- Diagnostics cover:
  - missing `(` / `)` / expression,
  - extra trailing tokens,
  - non-integral expressions (`char *`, `double`),
  - duplicate `thread_limit` clauses,
  - non-value identifiers,
  - negative constant expressions.

Dependencies and integration role:
- Uses Clang `-verify` expected diagnostics and runs in both `-fopenmp` and `-fopenmp-simd`.
- Serves as semantic validation coverage for OpenMP clause parsing before any IR lowering.

Risks:
- Some expressions are only parser/sema-valid, not runtime-safe, such as division by an uninitialized `z`; this file intentionally relies on syntax/typing checks rather than execution.
- Diagnostic wording is matched literally, so frontend message text changes will break the test.

Study notes:
- This file is useful for understanding which `thread_limit` arguments must be integral and strictly positive at compile time when constant-evaluable.
- Compare template cases carefully: `C` works because it is a value template parameter, `T` fails because it is a type parameter.
