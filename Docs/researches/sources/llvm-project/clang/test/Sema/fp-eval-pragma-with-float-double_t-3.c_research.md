# Research: sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-3.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-3.c`
Purpose: same restriction test again, now for `#pragma clang fp eval_method(extended)`. Important symbols/config: mirrored `foo1`..`foo10` patterns and full run matrix; integration role is completeness across all accepted pragma arguments; risk/study note: redundancy here is intentional because each pragma value is user-visible syntax and can regress independently.
