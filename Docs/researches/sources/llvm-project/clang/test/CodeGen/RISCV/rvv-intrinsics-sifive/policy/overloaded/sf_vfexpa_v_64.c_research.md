# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexpa_v_64.c

Source group: `group-005711-8f3bb97e96e2`
Grouped report: `Docs/researches/groups/group-005711-8f3bb97e96e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexpa_v_64.c`
Codegen regression for overloaded SiFive RVV `__riscv_sf_vfexpa_*` wrappers on RV64 with `+xsfvfexpa64e`; it covers `vfloat64m{1,2,4,8}` plus policy variants `tu`, `tum`, `tumu`, and `mu`. It depends on `<sifive_vector.h>` and checks lowering to `llvm.riscv.sf.vfexpa{.mask}` with control immediates `2`, `0`, and `1`; useful study points are LMUL-to-mask matching (`vbool64_t`..`vbool8_t`) and overloaded builtin dispatch, with risk limited to brittle IR-shape assertions rather than semantic validation.
