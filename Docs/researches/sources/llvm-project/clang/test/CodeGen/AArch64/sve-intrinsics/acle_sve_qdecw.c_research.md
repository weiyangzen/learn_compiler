# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecw.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecw.c`
- Purpose: tests saturating decrement-by-word-count intrinsics for scalar counters and 32-bit vector data.
- Important symbols/config: visible pattern coverage includes `SV_ALL`, `SV_POW2`, `SV_VL1`..`SV_VL4`; the same macro harness is used as in other qdec files.
- Dependencies/integration: scalar forms call `llvm.aarch64.sve.{s,u}qdecw.n32/n64`; vector forms call `llvm.aarch64.sve.{s,u}qdecw.nxv4i32`.
- Risks/study notes: this file rounds out the qdec family by showing the 32-bit vector case; comparing it with `qdech` and `qdecd` highlights that only lane type and enum immediates vary, not the general lowering template.
