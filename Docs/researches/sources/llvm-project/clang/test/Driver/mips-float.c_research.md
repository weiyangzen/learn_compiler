# Research: sources/llvm-project/clang/test/Driver/mips-float.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mips-float.c`
Purpose: checks MIPS float-ABI normalization across `-mhard-float`, `-msoft-float`, `-mfloat-abi=*`, `-mdouble-float`, `-msingle-float`, and `-mips16`, including a FreeBSD soft-float default. Important checks tie target features like `+soft-float`/`+single-float` to emitted `-mfloat-abi` values. Integration role: preserves the frontend/backend contract for floating-point calling convention and feature bits on MIPS. Study note: single-float and soft-float are orthogonal in some combinations here.
