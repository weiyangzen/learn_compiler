# Research: sources/llvm-project/clang/test/CodeGen/x86_32-align-linux.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/x86_32-align-linux.c`
Vararg alignment regression on 32-bit x86 for vector types `__m128`, `__m256`, `__m512`, checking `llvm.ptrmask` alignment to 16/32/64 bytes and that callers pass vector varargs directly. Integration role is `va_arg` lowering under different vector widths; the main risk is backend or frontend changes in vector ABI/alignment policy.
