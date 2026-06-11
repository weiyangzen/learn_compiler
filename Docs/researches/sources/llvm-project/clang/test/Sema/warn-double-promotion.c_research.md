# Research: sources/llvm-project/clang/test/Sema/warn-double-promotion.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-double-promotion.c`
- Purpose: tests `-Wdouble-promotion` for implicit precision-increasing float conversions in C/C++ expression contexts.
- Important symbols: return-value functions, assignment cases, argument passing, binary operators, compound assignments, and a TODO-marked conditional-operator gap.
- Dependencies/integration: Apple x86_64 target; explicit casts suppress warnings and document the intended escape hatch.
- Risks/study notes: good reference for where the warning fires today versus known omissions (`*=` back-conversion cases and conditional operator cases).
