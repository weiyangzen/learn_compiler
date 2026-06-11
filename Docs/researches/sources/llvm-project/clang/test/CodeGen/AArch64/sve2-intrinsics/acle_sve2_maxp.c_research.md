# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_maxp.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_maxp.c`
- Purpose: broad pairwise max coverage for signed integer, unsigned integer, and floating-point vectors under `_m` and `_x`.
- Important symbols/config: same standard SVE2 test scaffold; visible element widths are 8/16/32/64 for integers and 16/32/64 for floats.
- Dependencies and lowering: uses `llvm.aarch64.sve.smaxp.*`, `umaxp.*`, and `fmaxp.*`; 8-bit integer predicates stay as full `svbool_t`, while wider lanes narrow via `convert.from.svbool.*`.
- Integration role: validates the core ACLE-to-IR mapping for pairwise maximum across scalar kinds and widths.
- Risks/study notes: useful comparison file against `maxnmp`; the former checks ordinary pairwise max, the latter checks floating “number” semantics.
