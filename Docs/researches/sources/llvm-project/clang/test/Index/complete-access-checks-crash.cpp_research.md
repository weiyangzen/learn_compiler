# Research: sources/llvm-project/clang/test/Index/complete-access-checks-crash.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-access-checks-crash.cpp`
Purpose: tiny crash regression for code completion on `Derived().` where only a protected base member exists. The check is not just correctness but stability: `bar()` must appear marked `(inaccessible)` instead of crashing during access filtering.
