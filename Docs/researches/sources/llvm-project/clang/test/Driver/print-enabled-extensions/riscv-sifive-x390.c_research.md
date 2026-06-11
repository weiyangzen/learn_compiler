# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x390.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x390.c`
Purpose: tests another high-end SiFive vector CPU with experimental extensions. Important symbols are large vector-length guarantees (`zvl1024b` through `zvl64b`), crypto source `zkr`, cache-discard/flush vendor extensions, and experimental control-flow protection entries `zicfilp` and `zicfiss`. Integration role: regression coverage for broad vector-length and security-related extension reporting. Risk/study note: the distinction between stable and “Experimental extensions” blocks is part of the contract.
