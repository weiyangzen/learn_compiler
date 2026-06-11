# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_collapse_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_collapse_messages.cpp`
Purpose: negative parser/semantic test for `#pragma omp parallel for collapse(...)` under both `-fopenmp` and `-fopenmp-simd`, across pre-C++11 and C++11 modes. It checks syntax recovery, integral-constant-expression rules, positivity, duplicate clause rejection, and required loop-nest depth.

Important symbols/configuration: `tmain<T,S,N,ST>` exercises template-dependent cases; `foobool`, forward-declared `S1`, and `N/ST` drive non-constant, invalid-type, and non-positive diagnostics. `expected-error/note/warning` annotations are the oracle.

Dependencies/integration: depends on Clang’s OpenMP clause parser, constant-expression evaluation, template instantiation diagnostics, and loop association logic for collapsed `parallel for`.

Risks/study notes: many cases intentionally combine malformed pragma text with later loop-shape errors, so diagnostic ordering matters. Good file for studying how Clang distinguishes parse errors from semantic “expected N loops” checks.
