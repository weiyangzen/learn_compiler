# Research: sources/llvm-project/clang/test/CodeGenCXX/2003-11-29-DuplicatedCleanupTest.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2003-11-29-DuplicatedCleanupTest.cpp`
Cleanup CFG stress test with repeated gotos, nested scopes, and destructor calls. The RAII type `F` and functions `atest`, `test`, `test3`, `test4` probe duplicate cleanup elimination and correctness.
