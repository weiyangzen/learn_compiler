# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_collapse_messages.cpp

Source group: `group-005853-8f99d04f8d08`
Grouped report: `Docs/researches/groups/group-005853-8f99d04f8d08_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_collapse_messages.cpp`
Purpose: negative parser/semantic test for `#pragma omp distribute parallel for collapse(...)` under both `-fopenmp` and `-fopenmp-simd`, across default/C++98/C++11 modes.

Important symbols/configuration:
- `tmain<T,S,N,ST>` and `main` duplicate cases in template and non-template contexts.
- `foobool(int)` forces non-constant expressions.
- `S1`/template parameter `S` exercise “does not refer to a value” diagnostics.
- `RUN:` lines use `-verify` and `-Wuninitialized`; diagnostics are encoded via `expected-error`, `expected-warning`, `expected-note`.

Dependencies/integration role:
- Depends on Clang’s OpenMP parser/semantic analysis and `-verify` test harness.
- Validates clause parsing, constant-expression checking, positive-integer requirements, duplicate `collapse` rejection, and required loop-nest depth enforcement.
- Template instantiation notes verify diagnostics survive dependent contexts.

Risks:
- Very diagnostic-string-sensitive; wording or note-location changes will break the test.
- Mixes syntax, semantic, and instantiation coverage in one file, so unrelated frontend changes can cause churn.

Study notes:
- `collapse` must parse as a parenthesized strictly positive integral constant expression.
- Value controls expected loop nest count; tests intentionally provide too few loops.
- Extra-token warnings and malformed parentheses are explicitly covered.
