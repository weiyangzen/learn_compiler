# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_abs.c

Source group: `group-005122-60d281e70e6b`
Grouped report: `Docs/researches/groups/group-005122-60d281e70e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_abs.c`
Purpose: CodeGen test for unary absolute-value intrinsics `svabs` over signed integer and floating-point SVE vectors.

Important symbols/configuration: same shared `MODE_ATTR` and `SVE_ACLE_FUNC` macro setup as other SVE tests. `test_svabs_*` functions cover `_z`, `_m`, and `_x` forms for `s8/s16/s32/s64` and `f16/f32/f64`. Checks verify lowering to `llvm.aarch64.sve.abs` for integers and `llvm.aarch64.sve.fabs` for floating point, with the first intrinsic operand acting as the inactive-lane passthrough: `zeroinitializer` for `_z`, explicit `inactive` for `_m`, and `undef` for `_x`.

Dependencies: `<arm_sve.h>` and the same Clang/opt/FileCheck pipeline; requires SVE and also accepts SME-mode parsing via `MODE_ATTR`.

Integration role: ensures Clang preserves ACLE inactive-lane semantics for unary predicated builtins and emits the correct signed-integer vs floating-point LLVM intrinsic family.

Risks: unary tests are compact but rely on exact passthrough operand placement; a backend/API change in intrinsic signature order would break many checks. The `_x` cases intentionally encode undefined inactive lanes, so they are sensitive to IR canonicalization.

Study notes: this file is a clean example of how `_z/_m/_x` map onto passthrough operands in LLVM IR. Compared with `abd`/`add`, it isolates predication semantics from binary operand complexity.
