# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfwmacc_4x4x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfwmacc_4x4x4.c`
Purpose: tests overloaded non-policy widening BF16 multiply-accumulate wrappers for the `xsfvfwmaccqqq` extension.

Important symbols/configuration:
- `RUN` enables `+zvfbfmin` and `+xsfvfwmaccqqq`.
- Wrapper `__riscv_sf_vfwmacc_4x4x4(...)` lowers to `llvm.riscv.sf.vfwmacc.4x4x4.*`.
- FileCheck expects trailing immediate `i64 3`, indicating non-policy behavior.

Dependencies/integration role:
- Validates BF16 vector type plumbing from `sifive_vector.h` through Clang and LLVM.
- Covers LMUL scaling between BF16 inputs and widened `f32` accumulators.

Risks:
- BF16 support depends on both target feature gating and correct typedef mapping; failures may look like type mismatches rather than intrinsic mismatches.
- The asymmetric operand shapes (`vs1` fixed at `vbfloat16m1_t`, varying `vs2`) are easy to misread.

Study notes:
- This file checks a specialized tensor-like shape intrinsic rather than generic RVV arithmetic.
- The suffix `4x4x4` is reflected in operand vector widths, not just naming.
