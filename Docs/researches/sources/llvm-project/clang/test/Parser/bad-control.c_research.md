# Research: sources/llvm-project/clang/test/Parser/bad-control.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/bad-control.c`
Purpose: ensures `break` and `continue` misuse is diagnosed even inside GNU statement expressions and `for` init clauses. The file uses plain invalid statements plus nested `({ ... })` constructs. Integration role is control-flow statement context validation.
