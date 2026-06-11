# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_ldr.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_ldr.c`
- Purpose: tests ZA tile restore/load builtins `svldr_za` and `svldr_vnum_za`.
- Important symbols/config: functions are `__arm_out("za")`; immediate vnums `0`, `15`, `16` and a variable `vnum` case are all exercised.
- Dependencies/integration: lowers directly to `llvm.aarch64.sme.ldr.p0`, with variable vnum truncated from `i64` to `i32`.
- Risks/study notes: this file mainly guards builtin-to-intrinsic selection and vnum plumbing; the `16` case is notable because the test accepts a larger immediate rather than constraining to smaller examples.
