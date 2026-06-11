# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfnrclip_xu_f_qf.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfnrclip_xu_f_qf.c`
This file mirrors the signed narrowing-clip test but for unsigned destinations via `__riscv_sf_vfnrclip_xu_f_qf_*`, producing `vuint8*` results from `vfloat32*` inputs. It again validates lowering to `llvm.riscv.sf.vfnrclip.xu.f.qf{.mask}` with immediate `7` plus masked-control `3`; the useful study contrast is that signedness changes the intrinsic family and result typedefs but preserves the same LMUL/mask structure and the same limitation to IR-shape testing.
