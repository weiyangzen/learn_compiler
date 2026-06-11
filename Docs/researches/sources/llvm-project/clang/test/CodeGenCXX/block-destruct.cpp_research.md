# Research: sources/llvm-project/clang/test/CodeGenCXX/block-destruct.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/block-destruct.cpp`
Very small test ensuring a `__block` object with a non-trivial destructor gets destroyed. `struct A { ~A(); }` and `f()` are enough; FileCheck looks for `_ZN1AD1Ev`. This protects block/byref cleanup generation for local lifetime end.
