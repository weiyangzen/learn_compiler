# Research: sources/llvm-project/clang/test/SemaCXX/deprecated-copy.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deprecated-copy.cpp`
Purpose: warns on deprecated implicit copy construction caused by user-declared copy assignment, including `=default` and `=delete` cases. Symbols are `A`, `B`, and `S`/`PR45634`. Integration role: ensures both deleted and defaulted declarations still count as user-declared for deprecation diagnostics.
