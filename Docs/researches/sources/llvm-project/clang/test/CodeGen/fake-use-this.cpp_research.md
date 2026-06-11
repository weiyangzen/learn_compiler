# Research: sources/llvm-project/clang/test/CodeGen/fake-use-this.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fake-use-this.cpp`
Purpose: checks mode `-fextend-variable-liveness=this` emits a fake use only for `this`. `C::test` computes `res`, calls `bar()`, then returns; integration role is fine-grained fake-use policy.
