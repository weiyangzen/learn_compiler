# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_addv.c

Source group: `group-005122-60d281e70e6b`
Grouped report: `Docs/researches/groups/group-005122-60d281e70e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_addv.c`
Purpose: tests `svaddv`, the horizontal add reduction builtins for signed, unsigned, and floating-point SVE vectors.

Important symbols/configuration: shared `MODE_ATTR` and `SVE_ACLE_FUNC`; functions `test_svaddv_*` cover integer widths `s8/s16/s32/s64`, `u8/u16/u32/u64`, and floats `f16/f32/f64`. Checks verify lowering to `llvm.aarch64.sve.saddv`, `uaddv`, and `faddv`, with predicate narrowing for wider element sizes and scalar returns (`i64`, `half`, `float`, `double`).

Dependencies: `<arm_sve.h>`, Clang/opt/FileCheck, SVE target, plus SME-compatible parsing.

Integration role: validates reduction-style ACLE builtins that consume a predicate and vector and return a scalar, covering signedness-sensitive integer reductions and floating-point reduction lowering.

Risks: integer reductions all return 64-bit scalars here, so type-width assumptions are concentrated in the intrinsic contract; any change in frontend builtin typing or intrinsic signature would surface quickly. Predicate narrowing remains a repeated edge.

Study notes: this file is the reduction counterpart to `add.c`; unlike `svadda`, there is no explicit initial accumulator, so it helps separate pure reduction semantics from accumulate semantics.
