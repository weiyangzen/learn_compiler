# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-n45.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-n45.c`
Purpose: checks `riscv32 -mcpu=andes-n45`. The expected output matches the other 32-bit Andes non-vector profiles, including `zcf` and `xandesperf`. Integration role: additional CPU-name coverage for Andes microarchitecture variants. Risk/study note: the ISA string is the quickest study artifact for understanding exactly which implied extensions Clang prints.
