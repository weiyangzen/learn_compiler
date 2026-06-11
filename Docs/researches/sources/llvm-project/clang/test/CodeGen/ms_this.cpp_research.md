# Research: sources/llvm-project/clang/test/CodeGen/ms_this.cpp

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_this.cpp`
Purpose: verifies that implicit `this` is addressable from MS asm inside methods on x64 Windows. `t1::runc`, `t2::runc`, and `s::func` load `[this]` and use it as an asm operand. Integration role is method-context variable exposure to `-fasm-blocks`; risk is broken `this` lookup or incorrect operand capture.
