# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdech.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdech.c`
- Purpose: checks saturating decrement-by-halfword-count intrinsics for scalar counters and 16-bit vector lanes.
- Important symbols/config: pattern immediates exercise `SV_VL32`, `SV_VL64`, `SV_VL128`, `SV_VL256`, `SV_MUL4`, and `SV_MUL3`.
- Dependencies/integration: scalar paths use `llvm.aarch64.sve.{s,u}qdech.n32/n64`; vector paths use `llvm.aarch64.sve.{s,u}qdech.nxv8i16`.
- Risks/study notes: good comparison point with `qdecb/qdecd/qdecw`; only the element-size-specific intrinsic family and vector lane type change, but the ACLE surface pattern is otherwise uniform.
