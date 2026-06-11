# Research: sources/llvm-project/clang/test/Analysis/taint-checker-callback-order-without-definition.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-checker-callback-order-without-definition.c`
Purpose: same callback-order verification as the prior file, but with `fgets` only declared, not defined. FileCheck asserts the same `PreCall` then `PostCall` taint-preparation order for `fopen` and `fgets`. Integration role: confirms the checker behaves consistently across modeled external calls and analyzable definitions. Study note: comparing these two files isolates whether inlining affects taint callback sequencing.
