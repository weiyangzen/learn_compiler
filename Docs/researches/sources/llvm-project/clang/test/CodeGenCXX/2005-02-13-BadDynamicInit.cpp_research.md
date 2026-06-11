# Research: sources/llvm-project/clang/test/CodeGenCXX/2005-02-13-BadDynamicInit.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2005-02-13-BadDynamicInit.cpp`
Checks that a self-referential aggregate initializer (`shared_null = { shared_null.array }`) does not spuriously create dynamic initialization (`llvm.global_ctors`). Integration role is static initializer self-reference folding.
