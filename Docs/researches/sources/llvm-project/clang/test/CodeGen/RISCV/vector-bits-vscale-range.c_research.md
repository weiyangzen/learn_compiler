# Research: sources/llvm-project/clang/test/CodeGen/RISCV/vector-bits-vscale-range.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/vector-bits-vscale-range.c`
Purpose: Checks how Clang annotates functions with `vscale_range` from RISC-V vector feature sets and explicit `-mvscale-min/-mvscale-max`. Important configuration is the matrix of `+v`, `+zve64x`, `+zvl512b`, and bounded/unbounded `mvscale`; the only symbol is `func()`. Integration role is front-end attribute emission rather than intrinsic lowering, especially ABI-visible function attributes consumed by later LLVM passes. Risk/study note: the file proves attribute presence/absence, not whether later optimization stages honor those bounds.
