# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_acge.c

Source group: `group-005122-60d281e70e6b`
Grouped report: `Docs/researches/groups/group-005122-60d281e70e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_acge.c`
Purpose: tests ACLE `svacge` absolute-compare-greater-or-equal intrinsics for floating-point vectors.

Important symbols/configuration: `test_svacge_f16/f32/f64` and scalar forms `test_svacge_n_f32/_f64`. Checks verify lowering to `llvm.aarch64.sve.facge`, with `svbool_t` converted down to element-width predicates and then converted back to full `svbool_t` via `llvm.aarch64.sve.convert.to.svbool`. Scalar RHS forms are splatted before comparison.

Dependencies: `<arm_sve.h>`, SVE target support, Clang/opt/FileCheck toolchain.

Integration role: confirms that predicate-producing ACLE compares are lowered to boolean-vector intrinsics and that result mask re-expansion to `svbool_t` is correct.

Risks: compare tests are sensitive to operand order and bool-mask conversion width. Only `_n_f32` and `_n_f64` scalar forms are present in the visible file, so this file should not be treated as a full matrix beyond what is shown.

Study notes: useful for understanding the standard predicate-returning pattern: `svbool_t` narrow conversion, intrinsic compare, then `convert.to.svbool`.
