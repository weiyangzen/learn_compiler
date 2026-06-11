# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pext.c

Source group: `group-005158-2f1cd344b52b`
Grouped report: `Docs/researches/groups/group-005158-2f1cd344b52b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pext.c`
Purpose: CodeGen test for `svpext_lane_*` predicate-extract intrinsics, including single-predicate results and `x2` tuple results, under SVE2.1 and SME/SME2 streaming mode.

Important symbols/configuration:
- `ATTR` becomes `__arm_streaming` under SME, otherwise empty.
- `RUN:` lines cover both SVE2.1 and SME2 feature sets, IR generation, C++, and assembly parsing.
- Test cases focus on a few representative lane immediates (`0`, `3` for single results; `0`, `1` for `x2` results), which are enough to prove immediate plumbing.

Dependencies and lowering:
- Includes `<arm_sve.h>`.
- Single-result forms lower to `@llvm.aarch64.sve.pext.nxv{16,8,4,2}i1`.
- Non-`c8` forms then widen back to canonical `svbool_t` with `llvm.aarch64.sve.convert.to.svbool.*`.
- `x2` forms lower to `@llvm.aarch64.sve.pext.x2.*`, then explicitly `extractvalue` each narrow predicate, convert each back to `svbool_t`, and rebuild the aggregate with `insertvalue`.

Integration role:
- Protects the frontend mapping for count-driven predicate extraction, including tuple-return handling and bool-width conversions.
- Confirms that streaming-mode attributes do not alter intrinsic selection.

Risks/study notes:
- This file is narrower than the load tests but stresses an ABI-sensitive area: returning predicate aggregates after width conversion.
- Only a subset of immediates is covered, so range checking/diagnostic behavior is outside scope.
- The repeated convert/extract/insert sequence is the key study pattern: internal predicate widths match lane granularity, while public ACLE `svbool_t` surfaces as the widened form.
