# Research: sources/llvm-project/clang/test/Driver/mips-as.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mips-as.c`
Purpose: very broad assembler-invocation test for MIPS when `-fno-integrated-as` is used. It checks CPU/ABI/endianness flags, PIC vs non-PIC handling (`-KPIC`, `-mno-shared`, `-call_nonpic`), aliases, MIPS16/micromips/DSP/MSA/floating-point flag ordering, and many last-option-wins cases. Integration role: validates translation from Clang’s higher-level MIPS options into GNU assembler command lines. Risk: command lines are long and order-sensitive, but this is essential for external assembler compatibility.
