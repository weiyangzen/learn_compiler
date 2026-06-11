# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vector_uzpx2.c

Source group: `group-005120-0f651f0c2ccc`
Grouped report: `Docs/researches/groups/group-005120-0f651f0c2ccc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vector_uzpx2.c`
Purpose: Verifies `svuzp_*_x2` and `svuzpq_*_x2` tuple intrinsics lower to `llvm.aarch64.sve.uzp.x2.*` and `llvm.aarch64.sve.uzpq.x2.*`.

Important symbols/configuration: Same `<arm_sme.h>` plus `SVE_ACLE_FUNC` overload toggle. Functions accept one tuple argument and return the transformed tuple; all are `__arm_streaming`. The “q” forms are separated as 128-bit UZP cases and map to distinct LLVM intrinsic names.

Dependencies/integration: Exercises Clang builtin lowering for tuple unpack/permute operations across integer, float16/32/64, `bfloat16`, and `mfloat8`. Integrated with the standard LLVM CodeGen test flow using `opt -p mem2reg,instcombine,tailcallelim`.

Risks: Coverage is broad but shallow: every function is a one-liner, so only intrinsic selection and signature shape are checked. Because element families often collapse to the same IR lane type (`s8`, `u8`, `mf8` all use `nxv16i8`), a header-level type mixup could be hard to localize from IR alone.

Study notes: Useful for understanding tuple ABI coercion in generated IR: x2 tuples become LLVM aggregate returns of two scalable vectors, with no explicit predicate operand for these operations.
