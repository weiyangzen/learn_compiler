# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfnrclip_xu_f_qf_rm.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/sf_vfnrclip_xu_f_qf_rm.c`
This is the unsigned `_rm` companion, ensuring explicit control value `2` is passed through `__riscv_sf_vfnrclip_xu_f_qf_*_rm` and `*_rm_m` wrappers into the LLVM intrinsics. Integration-wise it completes the signed/unsigned and default/explicit-control matrix for this instruction family; the main study note is that only the immediate operand differs from the non-`_rm` file, so maintenance risk is duplicated coverage with magic constants that must stay aligned to header definitions.
