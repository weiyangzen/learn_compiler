# Research: sources/llvm-project/clang/test/Preprocessor/riscv-target-features-thead.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features-thead.c`
Purpose: validates T-Head vendor extension macros. It proves absence on base ISA and presence of `__riscv_xthead*` macros like `ba`, `bb`, `bs`, `cmo`, `condmov`, `fmemidx`, `mac`, `memidx`, `mempair`, `sync`, and `vdot`, all versioned `1000000`. Integration role is straightforward `-march` to predefine mapping. Risk is mainly namespace stability and exact version encoding.
