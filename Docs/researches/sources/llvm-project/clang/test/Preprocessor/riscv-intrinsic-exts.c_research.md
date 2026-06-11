# Research: sources/llvm-project/clang/test/Preprocessor/riscv-intrinsic-exts.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-intrinsic-exts.c`
Purpose: tests “intrinsic support” macros that reflect header/toolchain capability rather than current `-march`. It includes multiple RISC-V intrinsic headers and checks `__riscv_intrinsic_*` macros such as `b`, `v`, Andes, SiFive, crypto, and `zihintntl`. Dependency is on headers plus `riscv-registered-target`, using `%clang_cc1` with a single target feature. Study note: unlike normal target-feature tests, these macros describe available intrinsic families, not active ISA enablement.
