# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-a45.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-a45.c`
Purpose: same regression shape as `andes-a25` for another 32-bit Andes CPU. The visible extension set and ISA string are identical, so this primarily validates CPU-name mapping stability rather than a different feature mix. Integration role: alias/family coverage in the RISC-V CPU table. Risk/study note: duplicated expectations here are intentional guardrails around per-CPU metadata.
