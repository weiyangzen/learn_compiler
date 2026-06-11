# Research: sources/llvm-project/clang/test/Index/target-info.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/target-info.c`
Purpose: verify target-info reporting from the frontend. There are no declarations; `RUN` asks `c-index-test -test-print-target-info` for `i386-unknown-linux-gnu` and `x86_64-unknown-linux-gnu`, and `CHECK` asserts the triple plus pointer width 32 vs 64. Integration role: pure configuration/target-query test.
