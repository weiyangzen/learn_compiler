# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_16.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_16.c`
- Purpose: Tests policy-aware, non-overloaded 16-bit `sf_vfexp` builtins with explicit passthrough and mask policy variants.
- Important symbols/config: Covers `_tu`, `_tum`, `_tumu`, `_mu` suffix families for `f16mf4..m8`. Unmasked `_tu` passes `vd` as passthrough to plain intrinsic; masked forms use `llvm.riscv.sf.vfexp.mask.*` with policy immediates `2` (`tum`), `0` (`tumu`), `1` (`mu`).
- Dependencies/integration: Requires `+xsfvfexp16e`; these tests verify header-generated builtin naming and policy encoding, not just base intrinsic selection.
- Risks/study notes: This file is a direct map from mnemonic suffix to integer policy code, which is the key detail to study.
