# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vset-overloaded.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vset-overloaded.c`
- Purpose: Codegen regression for overloaded `__riscv_vset`, ensuring it lowers to generic LLVM `vector.insert` operations for many source/destination vector-size pairings.
- Symbols/config: `RUN` uses `riscv64` with `+f +d +v`; checks `llvm.vector.insert.*` instead of a RISC-V-specific intrinsic. The wrapper functions take an `index` parameter but always call `__riscv_vset(dest, 0, val)`.
- Integration/risk/study: This file studies overload-driven type selection and IR shape, not dynamic indexing. The hardcoded `0` means only the legal constant-index lowering path is exercised here; invalid-index behavior is intentionally separated into `vset-index-out-of-range.c`.
