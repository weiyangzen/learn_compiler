# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-trivial-initializer-struct.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-trivial-initializer-struct.cpp`
Simple zero-initialization regression for volatile struct globals and large multidimensional arrays of that struct. Key globals are `testPositions` and `arrayPositions`; the file protects zeroinitializer emission for trivial aggregates.
