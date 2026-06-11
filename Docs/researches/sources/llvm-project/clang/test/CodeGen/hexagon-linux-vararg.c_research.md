# Research: sources/llvm-project/clang/test/CodeGen/hexagon-linux-vararg.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hexagon-linux-vararg.c`
Purpose: detailed ABI test for Hexagon Linux `va_list` lowering, including register/stack spill areas, alignment of 64-bit and struct arguments, and struct copy-out from variadics. Important symbols are `struct AAA`, global `aaa`, functions `foo`, `test_align`, `struct LargeAligned`, and `test_large_aligned_vaarg`. Dependencies are target-specific varargs ABI layout, `llvm.va_start/end`, alignment masking, and memcpy-based aggregate extraction. Integration role is ABI-critical; risks are off-by-one register-area advancement or incorrect alignment masks, especially the explicit `-8` mask note.
