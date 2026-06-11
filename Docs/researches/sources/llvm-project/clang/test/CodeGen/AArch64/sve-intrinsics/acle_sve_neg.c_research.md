# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_neg.c

Source group: `group-005137-68a54b961c49`
Grouped report: `Docs/researches/groups/group-005137-68a54b961c49_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_neg.c`
- Purpose: Regression test for integer and floating `svneg*` predicated negation across signed integer and floating element widths.
- Important symbols/config: Functions cover `_z`, `_m`, `_x` for `s8/s16/s32/s64` and `f16/f32/f64`; integer lowering uses `llvm.aarch64.sve.neg.*`, floating lowering uses `llvm.aarch64.sve.fneg.*`.
- Dependencies: `<arm_sve.h>`, mask conversions for widths narrower than `svbool_t`, and FileCheck patterns for inactive-lane seed values (`zeroinitializer`, explicit `inactive`, or `undef`).
- Integration role: Checks Clang picks the correct intrinsic family by element type and threads the correct inactive operand for each predication mode.
- Risks: The file encodes exact IR seed operands, so innocuous lowering refactors can fail the test; it does not exercise unsigned integer negation or scalar forms.
- Study notes: This is a clean reference for how Clang represents inactive-lane policy in predicated unary ops: `_z` passes zero, `_m` passes caller-supplied inactive data, `_x` passes `undef`.
