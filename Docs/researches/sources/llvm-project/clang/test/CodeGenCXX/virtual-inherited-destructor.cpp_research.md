# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-inherited-destructor.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-inherited-destructor.cpp`
This is a smoke test that inheriting a virtual destructor through `B : A` and creating global `B x;` does not break IR emission. No fine-grained ABI assertions are present.
