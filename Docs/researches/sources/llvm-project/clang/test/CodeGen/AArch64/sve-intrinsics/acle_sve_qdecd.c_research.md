# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecd.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecd.c`
- Purpose: tests saturating decrement-by-doubleword-count intrinsics for scalar counters and vector 64-bit data.
- Important symbols/config: same naming harness; pattern variants cover `SV_VL4`..`SV_VL16` in the visible cases.
- Dependencies/integration: scalar functions call `llvm.aarch64.sve.{s,u}qdecd.n32/n64`; vector forms call `llvm.aarch64.sve.{s,u}qdecd.nxv2i64`; the count argument remains an immediate.
- Risks/study notes: this file shows the split between scalar loop-counter style qdec and vector element-wise qdec on 64-bit lanes; the shared mnemonic hides materially different IR signatures.
