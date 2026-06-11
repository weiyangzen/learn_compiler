# Research: sources/llvm-project/clang/test/Preprocessor/riscv-target-features-sifive.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features-sifive.c`
Purpose: checks SiFive and related vendor extension macros, including cache ops, vector crypto/FP helpers, and matrix/multimedia extensions. Important details are exact values (`1000000`, `6000`, `5000`, `2000`) and prerequisite combinations such as `xsfvfbfexp16e` requiring `zvfbfmin`, or `xsfmm*` requiring `zve32x`. Integration role is verifying dependency-aware ISA parsing, not just raw string acceptance. Risk is breadth: many vendor features are sampled here, so failures can come from extension dependency logic or version formatting.
