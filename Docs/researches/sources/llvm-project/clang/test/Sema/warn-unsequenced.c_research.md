# Research: sources/llvm-project/clang/test/Sema/warn-unsequenced.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unsequenced.c`
Comprehensive C11 test for unsequenced modification/access warnings. It covers arithmetic, assignment, function arguments, logical operators, conditionals, comma operators, aggregates, builtins, `_Generic`, `sizeof`, `_Alignof`, and a deliberate unreachable `if (0)` suppression case. This is the core sequencing UB regression suite; note a documented FIXME false positive with duplicated side effects under `&&` / `!`.
