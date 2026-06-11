# Research: sources/llvm-project/clang/test/CodeGenCXX/thunk-use-after-free.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/thunk-use-after-free.cpp`
Crash regression around complex templated inheritance and virtual dispatch thunk generation under optimization. There are no `FileCheck` assertions; the value is that this pattern used to trip memory checking tools during compilation.
