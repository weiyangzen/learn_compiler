# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vd4dots.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vd4dots.c`
Purpose: Verifies non-overloaded Andes vector dot-product intrinsic wrappers lower to the correct LLVM intrinsics for RV64.

Important symbols/configuration: Functions `test_nds_vd4dots_vv_*` and masked `_m` variants over `vint32*`/`vint64*`; all calls pass an immediate `i64 3` mode operand to `llvm.riscv.nds.vd4dots*`.

Dependencies: `<andes_vector.h>`, RISC-V vector types, target features `+zve64x` and `+xandesvdot`, LLVM intrinsic family `llvm.riscv.nds.vd4dots`.

Integration role: Confirms the Clang builtin header maps each LMUL/SEW specialization and mask type to the exact backend intrinsic signature.

Risks: Signature explosion makes this prone to copy/paste mismatches across vector widths and mask widths. The fixed trailing `3` operand is an ABI/API detail worth preserving.

Study notes: Masked forms add a `<vscale x N x i1>` mask but otherwise preserve the same intrinsic naming pattern; this file is a good catalog of the overload matrix.
