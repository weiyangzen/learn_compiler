# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmacc-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmacc-out-of-range.c`
Purpose: negative coverage for fused multiply-accumulate FP intrinsics with explicit RM. It checks vv/vf forms and all visible mask/tail policies.

Important symbols/configuration: `__riscv_vfmacc_*_f32m1_rm*` takes destination `vd`, multiplicand inputs, and bad RM `5`; valid RM range is `[0, 4]`. The signature shape differs from plain binary ops because `vd` is an accumulator input.

Dependencies/integration role: ensures ternary FP intrinsic metadata is validated consistently with binary FP operations. This matters because operand ordering and accumulator semantics can create separate builtin definitions.

Risks/study notes: use this file to study naming and parameter conventions for destructive-accumulate RVV FP intrinsics. Diagnostic coverage, not codegen, is the goal.
