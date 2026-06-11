# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_divr.c

Source group: `group-005127-582afc17b951`
Grouped report: `Docs/researches/groups/group-005127-582afc17b951_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_divr.c`
- Purpose: CodeGen regression test for reverse-division intrinsics `svdivr` and `svdivr_n`, again across signed/unsigned integer and floating-point types and `_z/_m/_x` variants.
- Important symbols/config:
  - Same compile matrix and macro harness as `acle_sve_div.c`.
  - Reverse semantics are encoded by operand order in the expected IR.
- Dependencies:
  - `arm_sve.h`
  - IR intrinsics `llvm.aarch64.sve.sdivr*`, `udivr*`, `fdivr*` for ordinary predicated forms.
  - `_x` cases reuse `.u` division intrinsics with operands swapped instead of dedicated `*divr.u` names.
- Integration role:
  - Ensures Clang preserves reverse-division semantics:
    - direct `svdivr*` intrinsics for `_z/_m`
    - swapped operands to `.u` intrinsics for `_x`
  - Scalar reverse forms similarly splat the scalar and place it on the numerator side.
- Risks:
  - The `_x` lowering is easy to regress because it depends on operand reversal rather than just intrinsic-family selection.
  - Like `div.c`, this is structural only; it does not validate runtime arithmetic edge cases.
- Study notes:
  - Best file here for understanding how Clang models “reverse” ACLE operations when LLVM has mixed intrinsic support between policy variants.
  - Comparing this file against `acle_sve_div.c` highlights exactly which expectations change: intrinsic name, operand order, or both.
