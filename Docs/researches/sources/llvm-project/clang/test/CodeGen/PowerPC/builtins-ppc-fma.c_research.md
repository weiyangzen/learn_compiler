# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fma.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fma.c`
Purpose: Verifies VSX fused multiply-add/subtract builtins map to the correct LLVM FMA or PPC-specific fnmsub forms.

Important symbols/configuration: `__builtin_vsx_xvmaddasp/adp` map to `@llvm.fma.*`; negative multiply-add variants are modeled as FMA plus `fneg`; subtract variants negate the addend before FMA; `xvnmsub*` map to `@llvm.ppc.fnmsub.*`. The globals are `volatile` to prevent optimization away of loads/stores.

Dependencies: Requires `+vsx` and PowerPC vector types represented via `vector_size`. Uses `FileCheck` against LLVM IR only.

Integration role: This is a core lowering test for VSX arithmetic builtins, specifically ensuring Clang chooses semantically correct IR building blocks for each sign/subtract variant.

Risks: Some variants are expressed via compositions (`fneg` plus `llvm.fma`) rather than dedicated intrinsics, so the test is sensitive to canonicalization changes. It also does not cover constrained FP behavior; that is handled separately in the strict-FP test.

Study notes: This file pairs naturally with `builtins-ppc-fpconstrained.c`: same builtin family, but here the concern is ordinary unconstrained lowering and sign handling.
