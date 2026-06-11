# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/riscv.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/riscv.h`
Defines the RISC-V JITLink edge-kind vocabulary: `EdgeKind_riscv` mirrors ELF relocation ordering from `RISCV.def` and documents fixup formulas for absolute, PC-relative, GOT/TLS-adjacent, relaxable call/alignment, delta, and ULEB128 cases. Dependencies are minimal (`JITLink.h`, `Compiler.h`); this header is an ABI-facing contract for graph construction / fixup code elsewhere, so the main risk is semantic drift between enum order, ELF relocation tables, and downstream relax/fixup implementations, especially around comments that mention future generic-fixup cleanup and a suspicious `R_RISCV_64` comment saying `uint32`.
