# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_tbl2.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_tbl2.c`
- Purpose/config: Tests 2-register table lookup ACLE builtins `svtbl2_*` for integer, floating-point, and bfloat16 SVE2 data types.
- Important symbols/deps: `sv*t*x2_t` tuple inputs are passed through `SVE_ACLE_FUNC`; `FileCheck` matches coercion of the 2-tuple into two intrinsic operands (`DATA_COERCE0/1`) and lowering to `llvm.aarch64.sve.tbl2.*`. Dependencies are `<arm_sve.h>` and standard SVE2 feature flags.
- Integration/risk/study notes: This is important ABI/tooling coverage because tuple argument lowering and C++ mangled names are easy to regress. It does not test out-of-range index semantics or larger `tblN` families.
