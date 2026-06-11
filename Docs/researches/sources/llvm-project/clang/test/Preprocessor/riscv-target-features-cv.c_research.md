# Research: sources/llvm-project/clang/test/Preprocessor/riscv-target-features-cv.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features-cv.c`
Purpose: validates Core-V extension predefines. It negative-checks plain targets, then positive-checks macros such as `__riscv_xcvalu`, `__riscv_xcvbi`, `__riscv_xcvbitmanip`, `__riscv_xcvmac`, `__riscv_xcvmem`, and `__riscv_xcvsimd`, all with value `1000000`. Dependency is only `-march` parsing across RV32/RV64. Study note: this is a narrow vendor-extension conformance slice, separate from intrinsic-header coverage.
