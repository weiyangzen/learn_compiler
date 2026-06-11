# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-nx45.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-nx45.c`
Purpose: validates `riscv64 -mcpu=andes-nx45`. Its feature set matches the non-vector 64-bit Andes files, emphasizing `rv64` plus `xandesperf` without vector or compressed single-precision `zcf`. Integration role: another alias/family regression check in the RISC-V driver path. Risk/study note: width-specific extension availability is the key distinction.
