# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_recpx.c

Source group: `group-005139-2bd86e1c3b78`
Grouped report: `Docs/researches/groups/group-005139-2bd86e1c3b78_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_recpx.c`
- Purpose: Covers predicated reciprocal-exponent builtins `svrecpx_*` for `f16/f32/f64` across `_z`, `_m`, and `_x` forms.
- Important symbols/configuration: Uses `-fclang-abi-compat=latest`, `MODE_ATTR`, and `SVE_ACLE_FUNC`; inactive-lane handling matches the established SVE predication pattern: zero for `_z`, passthrough operand for `_m`, and `undef` for `_x`.
- Dependencies/integration role: Verifies `svbool_t` narrowing with `convert.from.svbool` for each lane width and lowering to `llvm.aarch64.sve.frecpx.nxv8f16/nxv4f32/nxv2f64`.
- Risks/study notes: This file is the floating-point analogue of `acle_sve_rbit.c`. The main study point is predication lowering, not numerical behavior, and the exact inactive-value conventions are intentionally baked into the checks.
