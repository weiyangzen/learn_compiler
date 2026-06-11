# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmlldav.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmlldav.c`
- Purpose: Tests long multiply-accumulate reduction intrinsics that return 64-bit accumulators, including rounded variants (`vrml*`), signed/unsigned modes, exchange variants, and predicated forms.
- Important symbols/config: `vmlaldava*`, `vmlsldava*`, `vrmlaldavha*`, `vrmlsldavha*`, plus zero-accumulator `vmlaldav*` / `vrmlaldavh*`. Checks target `llvm.arm.mve.vmlldava*` and `llvm.arm.mve.vrmlldavha*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, Arm/AArch64 target registration, `mem2reg,sroa`.
- Integration role: Validates ABI-sensitive lowering of 64-bit accumulators into `{ i32, i32 }` intrinsic returns, including split/join logic with `lshr`, `trunc`, `extractvalue`, `shl`, and `or`.
- Risks: This file is especially sensitive to calling convention details because the source-level `int64_t/uint64_t` accumulator is split into low/high 32-bit pieces. Visible naming inconsistencies such as `test_vmlsldaxvaq_s16`, `test_vmlsldavxvq_s16`, and corresponding `_p_` forms look like test-function typos even though the checked intrinsic lowering is coherent.
- Study notes: The key pattern is “C intrinsic with 64-bit accumulator” => “LLVM intrinsic returning `{i32,i32}`”. Predicated forms add mask materialization before the same pack/unpack sequence.
