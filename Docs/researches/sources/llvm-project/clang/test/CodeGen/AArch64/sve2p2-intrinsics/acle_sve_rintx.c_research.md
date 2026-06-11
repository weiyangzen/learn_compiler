# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve_rintx.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve_rintx.c`
- Purpose: Extensive lowering test for SVE2.2 floating rounding intrinsics `svrint32x/z_*` and `svrint64x/z_*` on `f32` and `f64`, across `_m`, `_x`, and `_z` policy variants.
- Important symbols/config: `MODE_ATTR` enables SME streaming mode; `SVE_ACLE_FUNC(A1,A2,A3,A4)` assembles the four-part intrinsic names. Inactive-lane policy is visible in IR: `_m` passes an explicit inactive vector, `_x` passes `undef`, `_z` passes `zeroinitializer`.
- Dependencies: `<arm_sve.h>`, feature-gated SVE2.2/SME2.2 `RUN` lines, `opt` simplification, and C/C++ overloaded-form checks. Predicate narrowing uses `convert.from.svbool` for both 32-bit and 64-bit FP lanes.
- Integration role: Validates that the frontend distinguishes the four instruction families (`frint32x`, `frint32z`, `frint64x`, `frint64z`) and also preserves ACLE merge/zero/undef policy semantics in the generated LLVM call signature.
- Risks: No runtime verification of FP exception/rounding behavior; this only proves intrinsic selection and inactive-lane plumbing.
- Study notes: This file is a strong reference for how ACLE policy suffixes map to IR operands, independent of the specific rounding opcode.
