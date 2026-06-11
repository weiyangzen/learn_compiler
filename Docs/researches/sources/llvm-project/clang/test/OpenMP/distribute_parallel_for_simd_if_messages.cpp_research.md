# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_if_messages.cpp

Source group: `group-005860-9d9426cfd956`
Grouped report: `Docs/researches/groups/group-005860-9d9426cfd956_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_if_messages.cpp`

Purpose: Clang front-end negative/diagnostic test for OpenMP 4.5 parsing and semantic checks on `#pragma omp distribute parallel for simd` `if` clauses. The `// RUN:` lines drive `%clang_cc1` in both full OpenMP and `-fopenmp-simd` modes with `-verify`, so the file is asserting exact warnings/errors rather than runtime behavior.

Important symbols/configuration:
- `foo()` and `foobool(int)` are minimal helpers used to supply loop bodies and boolean-like expressions.
- `xxx(int)` specifically checks ordinary C/C++ warning interaction: uninitialized `cond` used inside `if(cond)` on the pragma.
- `template <class T, class S> int tmain(T argc, S **argv)` mirrors the non-template `main` coverage and adds template-dependent cases like `if (S)` to ensure type names are rejected as non-values.
- Forward declaration `struct S1;` is used in `main` to trigger the same “does not refer to a value” diagnostic outside templates.
- The test matrix covers malformed syntax (`if`, `if(`, `if()`, missing `)`), extra tokens, non-boolean/value misuse, duplicate `if` clauses, name modifiers (`parallel:`), invalid modifiers (`for`, `distribute`), and assignment-like/broken expressions.

Dependencies:
- Relies on Clang test harness features: `%clang_cc1`, `-verify`, and `expected-error` / `expected-warning` / `expected-note` annotations.
- Depends on OpenMP pragma parsing/semantic analysis being enabled by `-fopenmp` or `-fopenmp-simd`, and on OpenMP version gating via `-fopenmp-version=45`.
- Uses normal C++ parsing and warning machinery (`-Wuninitialized`) alongside OpenMP clause analysis.

Integration role:
- Acts as a regression guard for `if` clause handling on the combined `distribute parallel for simd` directive, especially around allowed modifier forms and duplicate-clause rules.
- Confirms consistent diagnostics in both templated and non-templated code paths, which matters because template parsing can defer or alter semantic checks.
- Verifies interplay with surrounding OpenMP constructs (`target`, `teams`) so the combined directive is exercised in a realistic nesting context.

Risks:
- Diagnostic-string coupling is high: wording changes in Clang diagnostics will break the test even if behavior is still correct.
- Coverage is intentionally parser/sema-focused; it does not test code generation or runtime semantics of valid `if` clauses.
- Repetition between `tmain` and `main` increases maintenance burden, though it also locks in template vs non-template behavior separately.

Study notes:
- The key rule visible here is that this directive accepts at most one plain `if` clause, or restricted named-modifier forms such as `if(parallel: argc)`, with certain modifiers explicitly rejected.
- The file is useful as a compact map of expected clause diagnostics for combined OpenMP directives, including how Clang distinguishes parser failures from semantic failures.
- The `expected-note` annotations show where Clang should point for matching parentheses or earlier conflicting clauses, which is part of the user-facing quality being tested.
