# Research: sources/llvm-project/clang/test/CodeGen/kr-func-promote.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/kr-func-promote.c`
Purpose: verifies old-style K&R function definitions undergo correct default argument promotions in IR. `a(x) short x;` must accept `i32`, and `b(f) float f;` must accept promoted `double` then truncate/store to `float`. Dependency is i386 unknown target. Integration role: legacy C parsing meets ABI-correct CodeGen. Risk/study note: the promoted IR signature, not the source spelling, defines calling convention compatibility.
