# Research: sources/llvm-project/clang/test/CodeGen/msp430-fp-elim.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/msp430-fp-elim.c`
Purpose: verifies frame-pointer elimination policy on MSP430. Default codegen must avoid FP prologue/epilogue, while `-mframe-pointer=all` must force them around the inline asm. Integration role is backend frame lowering; risk is unexpected FP usage affecting size and ABI expectations.
