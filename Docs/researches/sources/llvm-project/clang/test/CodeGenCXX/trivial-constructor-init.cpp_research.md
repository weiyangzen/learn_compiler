# Research: sources/llvm-project/clang/test/CodeGenCXX/trivial-constructor-init.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/trivial-constructor-init.cpp`
Checks that trivial/default constructors and static objects produce the right amount of emitted code: no unnecessary global for defaulted `B`, a real global for nontrivial array `c`, and no unwanted out-of-line destructor for `foo<int>`. Useful when touching global initialization elision or defaulted special member emission.
