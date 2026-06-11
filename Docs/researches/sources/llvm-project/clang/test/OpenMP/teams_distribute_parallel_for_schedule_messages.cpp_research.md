# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_schedule_messages.cpp

Source group: `group-005999-9edf098ac41d`
Grouped report: `Docs/researches/groups/group-005999-9edf098ac41d_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_schedule_messages.cpp`

Purpose: negative/diagnostic coverage for parsing and semantic checking of `schedule(...)` on `#pragma omp teams distribute parallel for`, under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration:
- `// RUN:` uses `%clang_cc1 -verify` with `-Wuninitialized`; diagnostics are asserted inline with `expected-error`, `expected-warning`, and `expected-note`.
- `tmain<T, S, N, ST>` is the main template stress case. It varies loop bounds and chunk expressions through template parameters, which lets the test trigger constant-evaluation and instantiation-sensitive diagnostics.
- Helper symbols are minimal: `foo()`, `foobool(int)`, forward-declared `S1`, and locals like `k`, `argc`, `argv`.

Dependencies:
- Depends on Clang’s `-verify` testing harness and OpenMP parser/sema behavior for composite directives `target` + `teams distribute parallel for`.
- Uses C++ template instantiation to verify deferred diagnostics and note emission.

Integration role:
- Exercises malformed syntax: missing `(`, missing `)`, empty clauses, invalid schedule kind tokens, extra trailing `)`.
- Exercises semantic rules: duplicate `schedule` clauses, invalid chunk expressions, non-value names (`S`, `S1`), non-integral expressions, non-positive integer chunk sizes, and misuse of `runtime` with a chunk.
- Covers both non-template and template-instantiated paths so diagnostics are validated in immediate and dependent contexts.

Risks:
- Diagnostic text is intentionally exact; wording changes in parser/sema will break this test even if behavior is otherwise acceptable.
- Several cases rely on subtle constant-expression outcomes from template parameters like `N` and `ST`; OpenMP rule changes or evaluation-order changes could alter expected failures.
- The invalid pragma near `schedule(dynamic, schedule(...` also checks “statement must be a for loop”, so unrelated parser recovery changes may cascade.

Study notes:
- This file is a map of accepted `schedule` kinds for this directive: `static`, `dynamic`, `guided`, `auto`, `runtime`, `monotonic`, `nonmonotonic`, `simd`.
- The test distinguishes parser recovery failures from semantic failures; that separation is useful when tracing regressions in `ParseOpenMP.cpp` versus Sema OpenMP checks.
- Template instantiations `tmain<int, char, -1, -2>` and `tmain<int, char, 1, 0>` are the key cases for non-positive chunk diagnostics.
