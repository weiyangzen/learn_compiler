# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-i128.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-i128.c`
Purpose: Tests z/Vector `<-> i128` lowering through `vecintrin.h` APIs under `-fzvector`. Important symbols are the volatile vector globals and `test()`, which exercises wide add/sub/carry, sum, GF multiply, multiply-sum, and bit-permute operations; many checks hinge on bitcasting `<16 x i8>` to `i128` and calling `llvm.s390.*q/*g` intrinsics. Integration role is C vector builtins routing to either generic integer ops or SystemZ-specific intrinsics with correct TBAA on volatile accesses. Risk/study note: this is dense but valuable for studying how zvector APIs bridge between vector types and scalar `i128`.
