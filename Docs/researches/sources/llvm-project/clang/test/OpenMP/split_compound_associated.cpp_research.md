# Research: sources/llvm-project/clang/test/OpenMP/split_compound_associated.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_compound_associated.cpp`
Checks that `split` can associate with a compound statement whose contained statement is the canonical `for` loop. The emitted IR must still contain `.split.iv`, proving the directive finds the loop inside `{ ... }` rather than requiring the `for` to be syntactically immediate. Dependencies are associated-statement handling in parser/Sema and transform application. Risk is overly strict association logic; study as a targeted parser/semantic edge case.
