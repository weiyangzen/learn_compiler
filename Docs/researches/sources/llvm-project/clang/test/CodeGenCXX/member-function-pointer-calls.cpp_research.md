# Research: sources/llvm-project/clang/test/CodeGenCXX/member-function-pointer-calls.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-function-pointer-calls.cpp`
Tests optimization of calls through member-function pointers, especially that `g1`/`g2` collapse to constants at `-O3`, while MinGW64 still passes member pointers indirectly as required by that ABI. The central dependency is `A` with virtual methods `vf1/vf2`; main risk is divergence between ABI-mandated calling convention/representation and optimizer devirtualization or constant-folding.
