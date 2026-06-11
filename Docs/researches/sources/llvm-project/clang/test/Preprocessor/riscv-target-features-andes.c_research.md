# Research: sources/llvm-project/clang/test/Preprocessor/riscv-target-features-andes.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features-andes.c`
Purpose: covers Andes-specific target-feature predefines. It first proves absence on plain `rv32i`/`rv64i`, then checks versioned macros like `__riscv_xandesperf 5000000` for individually enabled vendor extensions. Integration role is frontend parsing of `-march` extension names into numeric version macros. Risk is vendor namespace churn; the test is simple but tied to exact spelling and encoded version values.
