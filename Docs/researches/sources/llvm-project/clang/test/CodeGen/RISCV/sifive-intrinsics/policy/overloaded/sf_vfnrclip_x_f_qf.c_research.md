# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_x_f_qf.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_x_f_qf.c`
Purpose: Exhaustive overloaded API coverage for signed floating-to-integer narrowing clip `__riscv_sf_vfnrclip_x_f_qf_*` defaults. Important configuration is `+xsfvfnrclipxfqf`; important symbols are the `tu`, `tum`, `tumu`, and `mu` families and the checked intrinsics `llvm.riscv.sf.vfnrclip.x.f.qf` / `.mask`. Integration role: prove overload resolution from destination type and mask type, and verify policy encoding through the trailing immediates (`7` default rounding mode, then `2/0/1` for mask/tail policy). Risk/study note: this depends on header overload declarations being correct; the file does not test bad overload resolution or source-language diagnostics.
