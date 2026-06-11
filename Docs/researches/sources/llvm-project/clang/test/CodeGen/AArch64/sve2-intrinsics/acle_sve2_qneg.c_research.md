# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qneg.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qneg.c`
- Purpose: checks predicated signed saturating negate builtin `svqneg`.
- Important symbols/configuration: covers `_z`, `_m`, and `_x` forms for `s8/s16/s32/s64`; `_z` passes zero inactive values, `_m` passes an explicit inactive vector, and `_x` passes `undef`.
- Dependencies/integration: lowering targets `llvm.aarch64.sve.sqneg.*`; for 16/32/64-bit forms, `svbool_t` is narrowed with `convert.from.svbool`; unlike `qadd`, zeroing behavior is encoded via the intrinsic’s inactive argument rather than a separate `select`.
- Risks/study notes: strong study example for ACLE predication policies mapping into LLVM inactive operands; unsigned negate and diagnostic cases are intentionally absent.
