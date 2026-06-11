# Research: sources/llvm-project/clang/test/CodeGen/msp430-builtins.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/msp430-builtins.c`
Purpose: checks MSP430 lowering of `__builtin_powif`, `__builtin_powi`, and `__builtin_powil`. All should become `llvm.powi` intrinsics with a 16-bit exponent because MSP430 `int` is 16 bits. Integration role is target-width propagation into builtin lowering; risk is wrong intrinsic signature.
