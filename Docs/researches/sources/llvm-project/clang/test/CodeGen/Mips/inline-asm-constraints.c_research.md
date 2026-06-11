# Research: sources/llvm-project/clang/test/CodeGen/Mips/inline-asm-constraints.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/Mips/inline-asm-constraints.c`
Purpose: checks inline-asm operand constraint lowering on soft-float MIPS; the functions `read_float` and `read_double` must still pass FP values through general-register constraint `"r"` and emit the expected `$1` clobber pattern in IR; integration role is pinning constraint handling when hardware FP is disabled; risk/study note: only reads are tested, so output and multi-operand constraint behavior is elsewhere.
