# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldnf1sw.c

Source group: `group-005132-a22e4a921f84`
Grouped report: `Docs/researches/groups/group-005132-a22e4a921f84_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldnf1sw.c`
- Purpose: Non-faulting signed-word widening load coverage for `svldnf1sw_*`.
- Important symbols/config: compact file with only 64-bit result forms and `vnum` addressing.
- Dependencies/integration: checks `llvm.aarch64.sve.ldnf1.nxv2i32`, `convert.from.svbool.nxv2i1`, scalable-vector GEP for `vnum`, and final `sext` to `<vscale x 2 x i64>`.
- Semantics covered: signed 32-bit source widens to 64-bit via `sext` regardless of whether the API return type is `svint64_t` or `svuint64_t`.
- Risks/study notes: minimal surface area means lower maintenance cost but weaker addressing coverage; best read alongside `ldnf1uw.c` to see the signed/unsigned widening split cleanly.
