# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-pseudo-destructor-call.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-pseudo-destructor-call.cpp`
This file checks that `a->~A()` for a class with a virtual destructor lowers as a virtual call sequence: load vtable, fetch callee, call it. Integration role is correctness for pseudo-destructor syntax on polymorphic types.
