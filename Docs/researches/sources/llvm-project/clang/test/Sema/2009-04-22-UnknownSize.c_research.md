# Research: sources/llvm-project/clang/test/Sema/2009-04-22-UnknownSize.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Sema/2009-04-22-UnknownSize.c`
Purpose: regression for tentative definition of an incomplete type. Important code is `static struct foo s;` with expected error that the type is never completed. Integration role: completeness checking in Sema. Study note: `struct foo *p = &s;` ensures the tentative definition is actually referenced.
