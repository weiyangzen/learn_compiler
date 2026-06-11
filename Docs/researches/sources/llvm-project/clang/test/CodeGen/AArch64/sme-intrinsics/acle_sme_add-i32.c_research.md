# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_add-i32.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_add-i32.c`
- Purpose: ACLE lowering test for SME `svaddha_za32_*` and `svaddva_za32_*` intrinsics on 32-bit lanes.
- Important symbols/config: `SME_ACLE_FUNC` macro supports overloaded and non-overloaded ACLE spellings; functions are `__arm_streaming __arm_inout("za")`; immediate slice indices tested at `0` and `3`.
- Dependencies/integration: includes `<arm_sme.h>`; checks lowering to `llvm.aarch64.sme.addha/addva.nxv4i32` plus `svbool_t` narrowing via `llvm.aarch64.sve.convert.from.svbool.nxv4i1`.
- Risks/study notes: this is ABI/intrinsic binding coverage, not algorithmic logic; useful study point is how full-width `svbool_t` masks are converted to element-width predicates before the SME intrinsic call.
