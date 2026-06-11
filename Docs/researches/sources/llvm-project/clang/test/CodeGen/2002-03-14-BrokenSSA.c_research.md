# Research: sources/llvm-project/clang/test/CodeGen/2002-03-14-BrokenSSA.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-03-14-BrokenSSA.c`
Purpose: regression for uses not dominated by definitions in SSA building. Key code assigns `a = b + c` before initializing `b` and `c`; integration is compile-only; study note is intentionally undefined source used to stress internal SSA handling.
