# Research: sources/llvm-project/clang/test/CodeGenCXX/2012-02-06-VecInitialization.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2012-02-06-VecInitialization.cpp`
Simple regression for paren-initializing an ext-vector (`vec_t v(0);`). The checked `store <8 x i8>` confirms scalar-to-vector zero fill lowering.
