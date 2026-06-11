# Research: sources/llvm-project/clang/test/CIR/CodeGen/complex-cast.cpp

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/complex-cast.cpp`
Purpose: exhaustive cast coverage for complex/scalar/boolean conversions, complex-to-complex widening/narrowing, `__builtin_bit_cast`, lvalue bitcasts, and user-defined conversion to complex. Important configuration is `-mmlir` with IR dumps before `cir-canonicalize` and after `cir-lowering-prepare`; key symbols are global complex/scalar variables, `cir.cast` forms (`float_to_complex`, `int_complex_to_real`, `float_complex_to_bool`, etc.), `CX`, and the local `Point::operator int _Complex()`. Dependencies/integration: this is both a pass test and a codegen parity test, showing which abstract `cir.cast` ops survive and which are lowered into `cir.complex.real/imag/create` plus scalar casts before LLVM emission. Risks/study notes: best studied as a lowering matrix; many checks are intentionally redundant across implicit and explicit casts to lock down canonicalization stability.
