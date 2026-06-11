# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-ax45.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-ax45.c`
Purpose: validates `andes-ax45` with the same visible 64-bit extension bundle as `ax25`. Important checks remain the ordered extension rows and exact `rv64...` ISA string including `xandesperf5p0`. Integration role: ensures multiple 64-bit Andes CPU names share the intended default architecture contract. Risk/study note: a seemingly redundant file still matters because CPU alias handling can regress independently.
