# Research: sources/llvm-project/clang/test/CodeGen/2010-07-14-overconservative-align.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2010-07-14-overconservative-align.c`
Purpose: regression for not over-inflating alignment due to an aligned anonymous substruct. Key symbol is `struct s` and `s->word = 0;`; check expects an 8-byte aligned pointer load only where warranted.
