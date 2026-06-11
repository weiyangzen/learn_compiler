# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-align-struct.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-align-struct.c`
Purpose: Tests how ppc64 ABI handles aligned structs in fixed parameters and varargs.

Important symbols/configuration: `test1`–`test9` cover direct parameter passing for naturally aligned, 16-byte, and 32-byte aligned structs, plus char/complex-char cases. `test*va` functions verify `va_arg` pointer advancement, alignment masking via `llvm.ptrmask`, and memcpy-based extraction.

Dependencies: `<stdarg.h>`, Altivec type `vector int`, LLVM intrinsics `llvm.memcpy`, `llvm.ptrmask`.

Integration role: Encodes ABI rules for aggregate coercion, byval fallback, runtime realignment, and varargs slot handling.

Risks: Alignment-sensitive and architecture-specific. `test7` explicitly requires runtime realignment because incoming byval alignment is only 16 while the destination type is 32.

Study notes: Small aligned structs may be coerced to `[N x i128]`; large ones stay byval. Varargs retrieval rules differ sharply between ordinary 8-byte slots and 16-byte-aligned aggregates.
