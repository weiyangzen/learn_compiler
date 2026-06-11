# Research: sources/llvm-project/clang/test/Preprocessor/macro_rescan2.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_rescan2.c`
Purpose: additional rescan regression for function-like vs object-like follow-up macros. Important symbols are first `f(a) a*g` with object-like `g f`, then `g(a) f(a)`. Integration role: checks expansion staging produces `2*f(9)` vs `2*9*g`. Study note: this is a compact demonstration of how the disable set blocks immediate recursive reinvocation.
