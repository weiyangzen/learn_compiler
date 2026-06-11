# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_brka.c

Source group: `group-005124-dd109676dcb9`
Grouped report: `Docs/researches/groups/group-005124-dd109676dcb9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_brka.c`
- Purpose: tests `svbrka` predicate break-after intrinsics in zeroing and merging forms.
- Important symbols/config: same `MODE_ATTR` and `SVE_ACLE_FUNC` pattern as other SVE tests; only two wrappers are present: `test_svbrka_b_z` and `test_svbrka_b_m`.
- Dependencies: `<arm_sve.h>` and LLVM intrinsics `llvm.aarch64.sve.brka.z.nxv16i1` / `llvm.aarch64.sve.brka.nxv16i1`.
- Integration role: checks that predicate-only ACLE calls bypass element-width conversions and map directly to predicate IR; `_m` form additionally threads an explicit inactive predicate operand.
- Risks: narrow functional surface means this file only guards two spellings/modes; backend semantic changes around inactive predicate handling would show here first.
- Study notes: useful minimal example of how pure-predicate SVE builtins differ from data-vector builtins: no `convert.from.svbool`, no splats, no selects.
