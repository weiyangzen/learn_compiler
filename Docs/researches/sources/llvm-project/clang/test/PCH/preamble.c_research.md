# Research: sources/llvm-project/clang/test/PCH/preamble.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/preamble.c`
Purpose: validates `-preamble-bytes` skipping with an included PCH. A conflicting declaration `float f(int);` appears before the code region that uses macro `FOO(x)`; the test relies on the preamble skip so that this apparent conflict is never parsed in the use phase. Risk is incorrect byte-offset skipping when a PCH is involved.
