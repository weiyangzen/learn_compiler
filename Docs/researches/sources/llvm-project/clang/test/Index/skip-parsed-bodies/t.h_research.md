# Research: sources/llvm-project/clang/test/Index/skip-parsed-bodies/t.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/t.h`
Purpose: main header under the skip-body suite. Important symbols are `NS::C::{method_decl,method_def1,method_def2}`, `foo1`, conditional `foo2`, and shared `extern int some_val`; bodies intentionally reference undefined names `undef_val1`..`undef_val4` so the indexer can distinguish parsed versus skipped bodies. Integration role: central source of declarations for `t1.cpp`/`t2.cpp`/`t3.cpp`.
