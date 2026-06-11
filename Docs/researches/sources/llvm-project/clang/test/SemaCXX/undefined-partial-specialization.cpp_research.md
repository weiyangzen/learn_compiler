# Research: sources/llvm-project/clang/test/SemaCXX/undefined-partial-specialization.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/undefined-partial-specialization.cpp`
- Purpose: ensures Clang rejects out-of-line member definitions for a partial specialization that has only been declared, not defined.
- Important symbols/config: `GH61356::boo<T, true>` is forward-declared as a partial specialization, then `boo<T, true>::foo()` is defined out-of-line.
- Dependencies/integration: touches template specialization completeness rules and member definition validity.
- Risks/study notes: compact but important for class-template partial specialization bookkeeping.
