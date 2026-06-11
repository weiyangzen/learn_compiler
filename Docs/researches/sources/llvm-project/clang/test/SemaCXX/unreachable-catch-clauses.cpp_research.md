# Research: sources/llvm-project/clang/test/SemaCXX/unreachable-catch-clauses.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unreachable-catch-clauses.cpp`
- Purpose: diagnoses catch handlers shadowed by earlier, more general handlers.
- Important symbols/config: `BaseEx`, `Ex1`, typedef `Ex2`, plus the `GH61177` array-to-pointer throw case.
- Dependencies/integration: exception type matching, canonicalization, inheritance, and warning wording.
- Risks/study notes: the GH61177 case is important because “earlier handler catches it” is not always a truthful message when qualification/conversion details differ.
