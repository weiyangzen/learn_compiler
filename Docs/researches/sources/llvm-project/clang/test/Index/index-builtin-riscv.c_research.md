# Research: sources/llvm-project/clang/test/Index/index-builtin-riscv.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-builtin-riscv.c`
Target-specific builtin-type USR test for RISC-V vector types. The declaration `testRiscv(__rvv_int8mf8_t)` is indexed with `--target=riscv64 -target-feature +v`. Purpose is stable builtin-type USR encoding.
