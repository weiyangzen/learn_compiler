# Research: sources/llvm-project/clang/test/CodeGenCXX/virt-thunk-reference.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virt-thunk-reference.cpp`
This is a no-crash test for virtual thunks involving reference parameters in multiple inheritance. `C : A, B` overrides `aa(int&)` and `bb(int&)`; the file makes sure thunk generation succeeds.
