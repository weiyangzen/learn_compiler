# Research: sources/llvm-project/clang/test/Analysis/ctu/lookup-name-with-space.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/lookup-name-with-space.cpp`
End-to-end driver for the space-containing-USR support TU. It writes explicit externalDefMap entries with two lambda conversion operators, builds a PCH, and verifies CTU index parsing/loading succeeds despite spaces in the USR payload.
