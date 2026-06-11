# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adalp.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adalp.c`
- Purpose: Tests pairwise add-and-accumulate long intrinsics `svadalp*` with predicate policies `_z`, `_m`, `_x`.
- Important symbols/config: Predicates are converted from full `svbool_t` to lane-width-specific masks using `llvm.aarch64.sve.convert.from.svbool.*`; `_z` explicitly zeroes inactive accumulator lanes with `select`, while `_m`/`_x` pass `op1` directly. Checks signed `sadalp` and unsigned `uadalp`.
- Dependencies/integration/risks/study notes: This file is valuable for predicate-policy lowering, not just intrinsic selection. Risk is semantic drift between `_m` and `_x` being invisible at IR level here; both lower identically in these checks.
