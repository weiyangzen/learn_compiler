# Research: sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-1.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-1.c`
Purpose: verifies that using `float_t`/`double_t` inside `#pragma clang fp eval_method(source)` scopes is rejected unless `NOERROR` mode is active. Important symbols/config: many `RUN` permutations across C/C++, default eval methods, and the new constant interpreter; functions `foo1`..`foo10` exercise typedefs, `_Generic`, casts, `extern`, lambdas, and aliases; integration role is semantic enforcement around eval-method-dependent typedef names; risk/study note: diagnostics are line-offset sensitive because expected column counts differ between C and C++.
