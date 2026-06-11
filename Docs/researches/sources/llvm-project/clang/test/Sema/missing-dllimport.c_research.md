# Research: sources/llvm-project/clang/test/Sema/missing-dllimport.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/missing-dllimport.c`
- Purpose: ensures inline definition of a `dllimport` function does not trigger a missing-`dllimport` redeclaration complaint.
- Key symbols: `__declspec(dllimport) int __cdecl foo(void);` followed by inline definition.
- Integration/risk/study: Windows/MS extension compatibility check; low surface area.
