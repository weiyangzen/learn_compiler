# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vqmacc_4x8x4.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vqmacc_4x8x4.c`
This companion test checks the `__riscv_sf_vqmacc_4x8x4_i32m*` family for `+xsfvqmaccqoq`, again accumulating `i8` inputs into `i32` outputs but with a different encoded operand shape. The notable symbols are the changing `vs2` widths (`mf2` through `m4`) and the matching `llvm.riscv.sf.vqmacc.4x8x4.*` calls with immediate `3`; as with the prior file, it is primarily an overload/type-lowering guard, with risk from duplicated boilerplate and no semantic execution coverage.
