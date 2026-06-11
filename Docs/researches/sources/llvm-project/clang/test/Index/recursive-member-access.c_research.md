# Research: sources/llvm-project/clang/test/Index/recursive-member-access.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/recursive-member-access.c`
Purpose: regression test for extremely deep recursive `->first` member access chains in C. Important symbols are `struct rdar8650865`, field `first`, field `x`, and `test_rdar8650865`; the `CHECK` lines assert that libclang keeps every `MemberRefExpr` and final `DeclRefExpr`/token annotation intact across a 100+-step chain. Dependency surface is minimal and self-contained; risk/study note: the code is semantically fragile because nullness is ignored, but that is deliberate since the real target is AST traversal depth and source range stability.
