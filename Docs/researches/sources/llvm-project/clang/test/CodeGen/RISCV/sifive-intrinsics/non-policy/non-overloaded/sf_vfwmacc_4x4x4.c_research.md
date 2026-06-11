# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfwmacc_4x4x4.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfwmacc_4x4x4.c`
This regression targets SiFive widening BF16 multiply-accumulate wrappers `__riscv_sf_vfwmacc_4x4x4_*` under `+zvfbfmin` and `+xsfvfwmaccqqq`, accumulating into `vfloat32*` from BF16 inputs. The important symbols are the mixed-width operand types (`vbfloat16m1_t` fixed for `vs1`, scaled `vs2`, widened `vd`) and the intrinsic family `llvm.riscv.sf.vfwmacc.4x4x4.*` with trailing immediate `3`; study-wise this is a shape/typing test for specialized matrix-style instructions, with risk from opaque tile/control encodings and no masked or policy variants.
