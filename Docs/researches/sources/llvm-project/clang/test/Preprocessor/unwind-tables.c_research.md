# Research: sources/llvm-project/clang/test/Preprocessor/unwind-tables.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/unwind-tables.c`
Purpose: verifies when `__GCC_HAVE_DWARF2_CFI_ASM` is predefined. It should be absent on Windows or when async unwind tables / dwarf2 CFI asm support are disabled, and present on supported non-Windows or explicitly enabled cases. Dependencies include target, `-funwind-tables`, `-fno-asynchronous-unwind-tables`, `-fexceptions`, `-g`, and `-fdwarf2-cfi-asm`. Integration role is exposing unwind-assembly capability to headers or inline asm code.
