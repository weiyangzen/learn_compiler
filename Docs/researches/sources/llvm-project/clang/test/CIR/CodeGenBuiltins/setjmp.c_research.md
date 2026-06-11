# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/setjmp.c

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/setjmp.c`
Purpose: verifies that `setjmp`-family and `getcontext` declarations/calls are treated as `returns_twice` in CIR and LLVM, in C and C++, with and without `-fno-builtin`. Important symbols are the local prototype block, typedef’d single-element array buffer types, and checks on both emitted calls in `f()` and declaration attributes under `LLVM-DECL`; dependencies are frontend builtin knowledge plus ABI-sensitive function attributes. Integration role: guards one of the classic exceptional control-flow contracts that optimizers must respect; risk/study note: declaration ordering differs between CIR and classic codegen, so the test deliberately splits behavioral and declaration checks.
