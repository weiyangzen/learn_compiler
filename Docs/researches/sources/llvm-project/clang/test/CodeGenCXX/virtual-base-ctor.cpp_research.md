# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-base-ctor.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-base-ctor.cpp`
This optimization regression ensures the constructor of `B x;` with virtual base `A` constant-folds enough that globalopt can compute `y = 2`. `A::A()` stores `((this - &x)/sizeof(void*))`, and the optimized IR should reduce that to a constant global initializer. Study note: it couples virtual-base layout with whole-program constant evaluation.
