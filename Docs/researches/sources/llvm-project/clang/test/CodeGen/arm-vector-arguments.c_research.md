# Research: sources/llvm-project/clang/test/CodeGen/arm-vector-arguments.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-vector-arguments.c`
Purpose: ABI test for passing and returning vector types under 32-bit ARM Darwin soft-float. It checks both NEON aggregate returns (`vzipq_s8` returning `int8x16x2_t` via `sret`) and direct passing/return of GNU vector types from 8 to 64 bytes, with larger vectors using `sret` on return.

Dependencies/integration: uses `<arm_neon.h>` plus manual `__vector_size__` typedefs. Study note: the file shows the size threshold where direct LLVM vector returns stop and explicit return slots begin, which is useful for understanding Clang’s ABI lowering rather than NEON semantics.
