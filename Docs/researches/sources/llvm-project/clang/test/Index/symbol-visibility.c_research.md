# Research: sources/llvm-project/clang/test/Index/symbol-visibility.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/symbol-visibility.c`
Purpose: test visibility printing for explicitly attributed declarations. Symbols `foo1` and `foo2` carry `visibility("default")` and `visibility("hidden")`; `RUN` uses `-test-print-visibility -fvisibility=default`, and `CHECK` expects `Default` and `Hidden`. Study note: this is the high-level libclang reporting path, distinct from lower-level attribute indexing in `visibility.c`.
