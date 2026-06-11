# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccus_4x8x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccus_4x8x4.c`
Purpose: overloaded non-policy mixed unsigned/signed quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Checks `llvm.riscv.sf.vqmaccus.4x8x4.*` with trailing `3`.

Dependencies/integration role:
- Final piece of the non-policy overloaded `vqmacc*` matrix.

Risks:
- Same signedness-symbol ambiguity and copy/paste maintenance burden as sibling files.

Study notes:
- Compare only the intrinsic stem (`vqmacc`, `vqmaccu`, `vqmaccsu`, `vqmaccus`) across the family; the rest of the pattern is stable.
