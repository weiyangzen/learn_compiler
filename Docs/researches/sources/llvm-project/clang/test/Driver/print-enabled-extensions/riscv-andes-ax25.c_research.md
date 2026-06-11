# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-ax25.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-ax25.c`
Purpose: checks `riscv64 -mcpu=andes-ax25`. Key differences from the 32-bit Andes tests are `rv64` in the ISA string and absence of `zcf`, while retaining the same Andes performance vendor extension. Integration role: verifies width-specific ISA serialization and extension filtering for a 64-bit preset. Risk/study note: ABI/ISA-string correctness is the main thing to watch.
