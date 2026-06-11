# Research: sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-2.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-2.c`
Purpose: same semantic matrix as file `-1`, but for `#pragma clang fp eval_method(double)`. Important symbols/config: identical probe functions with pragma value changed to `double`; integration role is ensuring the restriction is attached to any pragma-altered eval method, not just `source`; risk/study note: this guards against accidentally treating `float_t`/`double_t` as ordinary typedefs inside changed FP-eval scopes.
