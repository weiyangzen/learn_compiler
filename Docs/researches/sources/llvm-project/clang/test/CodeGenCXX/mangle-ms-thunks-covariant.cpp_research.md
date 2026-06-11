# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-thunks-covariant.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-thunks-covariant.cpp`
Purpose: focused MS x64 test for covariant-return thunk naming. In `t1`, `C::f` overrides both `A::f` and `B::f`, and the file checks the main implementation plus the distinct vftable slot method and return-adjusting thunk. Integration role: ensures covariant thunk symbols and slot-specific names remain stable. Risk: one override can legitimately produce multiple related symbols, so missed emissions are easy.
