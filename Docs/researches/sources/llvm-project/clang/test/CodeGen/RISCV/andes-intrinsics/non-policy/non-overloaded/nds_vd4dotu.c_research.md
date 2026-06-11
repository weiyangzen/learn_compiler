# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vd4dotu.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vd4dotu.c`
Purpose: same structure as above, but for fully unsigned dot-product accumulation via `__riscv_nds_vd4dotu_vv_*`. Important symbols/config: CHECKs bind to `@llvm.riscv.nds.vd4dotu` and `.mask`; all operands are unsigned vector types, and the default non-policy path again lowers with immediate `3`. Dependencies/integration: this is a frontend-to-LLVM lowering test for Andes vector builtins under `+xandesvdot`, not a semantic runtime test. Risks/study notes: easy failure points are unsigned type propagation, intrinsic suffix selection (`u32`/`u64` families), and keeping mask element counts aligned with destination LMUL.
