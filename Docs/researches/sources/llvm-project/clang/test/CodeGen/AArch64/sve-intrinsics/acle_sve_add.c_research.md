# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_add.c

Source group: `group-005122-60d281e70e6b`
Grouped report: `Docs/researches/groups/group-005122-60d281e70e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_add.c`
Purpose: broad CodeGen test for predicated `svadd` across integer and floating-point types, vector-vector and vector-scalar forms, and `_z/_m/_x` predication modes.

Important symbols/configuration: shared `MODE_ATTR`/`SVE_ACLE_FUNC` macros; `test_svadd_*` spans signed/unsigned integer widths and `f16/f32/f64`, plus `_n_` scalar forms. Checks verify lowering to `llvm.aarch64.sve.add` / `fadd` and `.u` variants for `_x`, predicate narrowing for wider elements, scalar splats for `_n_`, and zeroing behavior for `_z`.

Dependencies: `<arm_sve.h>`, SVE-enabled Clang, `opt`, `FileCheck`, SME-compatible declaration support.

Integration role: core regression coverage for one of the most common SVE ACLE operations, exercising the main lowering patterns reused by many binary arithmetic builtins.

Risks: the file is large and highly repetitive, so template-generation mistakes can propagate widely. `_x` forms again depend on undef-style inactive behavior, and float/int paths intentionally diverge (`fadd` vs `add`), which is easy to blur in maintenance.

Study notes: if only one file is studied to learn predicated binary builtin lowering in this directory, this is the best candidate; it shows the full shape matrix without the extra semantic twist of compares or absolute-difference op selection.
