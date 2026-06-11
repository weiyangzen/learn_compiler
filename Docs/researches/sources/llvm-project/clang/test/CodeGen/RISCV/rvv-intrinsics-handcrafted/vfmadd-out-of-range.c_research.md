# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmadd-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfmadd-out-of-range.c`
Purpose: validates RM diagnostics for fused multiply-add intrinsics. It is structurally identical to `vfmacc` but targets the `vfmadd` family.

Important symbols/configuration: tested APIs are `__riscv_vfmadd_*_f32m1_rm*`, each invoked with RM `5` to trigger `[0, 4]` errors. Inputs include `vd`, `vs1`/`vs2`, or scalar `rs1`.

Dependencies/integration role: part of the FP fused-op semantic matrix. It confirms each mnemonic family has the same immediate validation plumbing despite separate builtin names.

Risks/study notes: differences from `vfmacc` are mnemonic/API identity rather than visible semantic checks. These paired files are useful when auditing generated intrinsic tables for omissions.
