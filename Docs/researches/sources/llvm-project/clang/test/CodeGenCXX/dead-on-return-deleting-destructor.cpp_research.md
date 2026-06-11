# Research: sources/llvm-project/clang/test/CodeGenCXX/dead-on-return-deleting-destructor.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dead-on-return-deleting-destructor.cpp`
Purpose: checks deleting destructors are not annotated `dead_on_return`. Important symbol is `Foo::~Foo()` checked on the `D0` entry point. Integration role: attribute correctness for lifetime-based optimization.
