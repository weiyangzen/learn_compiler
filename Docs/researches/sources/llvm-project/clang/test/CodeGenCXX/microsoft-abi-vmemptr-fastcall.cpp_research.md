# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vmemptr-fastcall.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vmemptr-fastcall.cpp`
Purpose: narrow test for virtual member-pointer thunk generation when the target method uses `__fastcall`. Important symbols are `A::__fastcall f`, `doit()`, and the generated `??_9A@@$BA@AI` thunk using `x86_fastcallcc` with `inreg this`. Integration role: ensures the generic virtual-member-pointer thunk machinery respects non-default calling convention lowering; risk is convention loss during thunk synthesis, and study note is that the body is otherwise the same vftable-load + `musttail` pattern seen in the generic vmemptr tests.
