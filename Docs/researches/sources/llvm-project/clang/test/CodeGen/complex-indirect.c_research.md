# Research: sources/llvm-project/clang/test/CodeGen/complex-indirect.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-indirect.c`
- Purpose: regression test for indirect passing of `__complex__ char` through a dereference in a call expression, specifically avoiding old crashes and unwanted byval lowering.
- Important symbols/configuration: declaration `void a(..., __complex__ char);`, wrapper `void b(__complex__ char *y) { a(..., *y); }`, triple `x86_64-apple-darwin10`.
- Dependencies/integration/risk/study notes: checks Clang lowers the final argument as `i16` instead of a byval aggregate, leaving alignment enforcement to the backend; tightly coupled to calling-convention lowering for tiny complex integer types.
