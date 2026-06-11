# Research: sources/llvm-project/clang/test/CodeGenCXX/member-init-union.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-init-union.cpp`
Another compile-only sanity test confirming union constructors can directly initialize alternate members `a` and `b` from overloaded constructors. It serves as a front-end acceptance check for union mem-initializer syntax rather than deep IR behavior.
