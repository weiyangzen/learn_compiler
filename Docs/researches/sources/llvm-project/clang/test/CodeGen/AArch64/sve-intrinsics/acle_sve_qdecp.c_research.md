# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecp.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecp.c`
- Purpose: verifies saturating decrement-by-popcount/predicate-activity intrinsics `svqdecp*` for scalar counters and vector data.
- Important symbols/config: `SVE_ACLE_FUNC` covers many suffixed entrypoints, including scalar counter forms parameterized by predicate granularity `_b8/_b16/_b32/_b64`.
- Dependencies/integration: scalar-result forms lower to `llvm.aarch64.sve.{s,u}qdecp.n32/n64.nxv*i1`; vector-result forms lower to `llvm.aarch64.sve.{s,u}qdecp.nxv*i{16,32,64}` after converting `svbool_t` to the lane-width-specific predicate type.
- Risks/study notes: this file is the clearest example that predicate width is semantically significant for qdecp; bugs here can arise from using the wrong predicate packing even when the scalar/vector data type is otherwise correct.
