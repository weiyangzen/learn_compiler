# Research: sources/llvm-project/clang/test/CodeGen/msp430-abi-complex.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/msp430-abi-complex.c`
Purpose: assembly-level ABI test for MSP430 complex-number passing and returning. The `complex_*_arg_*` functions check register/stack placement of real and imaginary parts for `int`, `long`, `long long`, `float`, and `double` complexes, while `complex_*_res` checks return conventions. Integration role is MSP430 ABI classification; risk is wrong component order or register allocation.
