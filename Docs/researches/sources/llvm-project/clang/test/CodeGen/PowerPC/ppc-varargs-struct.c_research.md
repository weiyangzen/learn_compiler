# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-varargs-struct.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-varargs-struct.c`
This is a detailed varargs ABI test for aggregate and scalar extraction. `testva` reads `struct x`, `int`, and on PPC64 `__int128_t`, with checks showing when `va_arg` pulls from the register-save area versus overflow area, how overflow pointers are aligned/masked, and that aggregates are materialized via `llvm.memcpy`. It integrates directly with `va_list` layout and PPC calling convention rules; the main risk is subtle ABI drift affecting only certain type classes.
