# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfnrclip_x_f_qf.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfnrclip_x_f_qf.c`
Non-overloaded SiFive intrinsic regression for signed narrowing clip/conversion wrappers `__riscv_sf_vfnrclip_x_f_qf_*`, enabled by `+xsfvfnrclipxfqf`; it maps `vfloat32*` sources plus scalar `float rs1` into `vint8*` results over several LMUL combinations. The file depends on `<sifive_vector.h>` and checks direct lowering to `llvm.riscv.sf.vfnrclip.x.f.qf{.mask}` with a wrapper-supplied immediate `7` and masked-control immediate `3`; study notes are the source/destination LMUL remapping and mask-type pairing, while risk is limited coverage because only `i8` destinations and IR immediates are exercised.
