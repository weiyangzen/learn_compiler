# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexpa_v_64.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vfexpa_v_64.c`
- Purpose: `vfexpa` lowering coverage for `f64` vector types, separated into its own file.
- Symbols/config: Requires `+xsfvfexpa64e`; checks `llvm.riscv.sf.vfexpa{.mask}` on `nxv1f64` through `nxv8f64`.
- Integration/risk/study: The split from `sf_vfexpa_v.c` reflects a distinct availability boundary for 64-bit support. That separation is likely the first place to look if only `f64` forms fail.
