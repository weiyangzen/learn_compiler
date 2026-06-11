# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_num_threads_messages.cpp

Source group: `group-005862-3a380b6856a9`
Grouped report: `Docs/researches/groups/group-005862-3a380b6856a9_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_num_threads_messages.cpp`
Purpose: negative `-verify` coverage for `num_threads` on `#pragma omp distribute parallel for simd` under both `-fopenmp` and `-fopenmp-simd`. It exercises parser failures, type checking, value constraints, duplicate-clause rejection, and template-instantiation diagnostics.

Important symbols/configuration: `foo()` is the loop body sink; `foobool(int)` supplies a valid integral-but-nonconstant expression; forward declarations `struct S1` and template parameter `typename S` are used to trigger “does not refer to a value”; `template <class T, typename S, int N> T tmain(...)` injects dependent and constant-expression cases, including `N = -1` and `N = 3`. `// RUN:` lines use `%clang_cc1 -verify ... -Wuninitialized`.

Dependencies/integration role: this is a Clang OpenMP parser/Sema regression test, not runtime code. It validates the combined directive path inside nested `target` and `teams` regions and checks that diagnostics survive template instantiation.

Risks: expected text is brittle to wording changes; malformed pragmas intentionally stack multiple parser errors/notes on one line; warning coverage includes “extra tokens ignored,” which can shift if pragma parsing changes.

Study notes: the valid baseline cases are `num_threads(argc)` and the template instantiation with `N=3`; the failure matrix covers missing parens, empty args, wrong types (`char *`), nonpositive values, duplicate clauses, non-values, and nested malformed `num_threads(...)` syntax.
