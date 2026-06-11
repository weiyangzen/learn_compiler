# Research: sources/llvm-project/clang/test/Parser/pragma-fp-contract.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-fp-contract.c`
- Purpose: tests `#pragma STDC FP_CONTRACT` and `#pragma clang fp` placement and argument validation in C.
- Key details: rejects pragmas inside non-leading function statements and within struct/union declarations; checks invalid `reassociate(fast)` / `reciprocal(fast)` arguments and same placement restrictions for `#pragma clang fp`.
- Integration/risk/study notes: pragma scope and option parsing are the focus.
