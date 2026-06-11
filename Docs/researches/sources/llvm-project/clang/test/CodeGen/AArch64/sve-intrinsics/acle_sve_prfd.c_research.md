# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfd.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfd.c`
- Purpose: analogous to `prfb`, but for doubleword prefetch (`svprfd`) and corresponding gather/indexed forms.
- Important symbols/config: same macro harness and immediate-policy coverage; `vnum` addressing uses doubleword vector units, and some gather helpers use explicit index scaling.
- Dependencies/integration: base form converts `svbool_t` to `<vscale x 2 x i1>` and calls `llvm.aarch64.sve.prf.nxv2i1.p0`; `svprfd_vnum` GEPs by `<vscale x 2 x i64>`; `*_base_index` cases multiply the scalar index by 8 via `shl`.
- Risks/study notes: this file makes the element-size scaling rules visible in IR; if the shift amount or GEP element type changes, the frontend/backend contract for memory stride has changed.
