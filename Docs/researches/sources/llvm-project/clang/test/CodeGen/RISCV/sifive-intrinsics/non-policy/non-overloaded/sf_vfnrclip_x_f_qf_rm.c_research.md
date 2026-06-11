# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfnrclip_x_f_qf_rm.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfnrclip_x_f_qf_rm.c`
This is the `_rm` variant of the prior test, verifying that explicit rounding/control arguments in `__riscv_sf_vfnrclip_x_f_qf_*_rm` are forwarded into the intrinsic call sites. The key difference is the constant `2` appearing in every unmasked and masked lowering instead of `7`, so its integration role is to guard immediate-argument plumbing rather than type selection; risk remains that the numeric control code is opaque in the test and there is no semantic check beyond exact IR operands.
