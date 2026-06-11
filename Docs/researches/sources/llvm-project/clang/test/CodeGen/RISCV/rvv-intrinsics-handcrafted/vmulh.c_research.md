# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulh.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulh.c`
Purpose: named-builtin counterpart to `vmulh-overloaded.c`. Important symbols/config: explicit intrinsics like `__riscv_vmulh_vv_i8mf4`, `__riscv_vmulh_vx_i16m8_m`, etc., under `+zve32x`; FileCheck matches `llvm.riscv.vmulh*` IR. Dependencies/integration: confirms explicit RVV builtin spellings from `<riscv_vector.h>` lower correctly across widths and mask variants. Risks/study notes: because the file is essentially a generated matrix, its value is broad coverage rather than bespoke logic.
