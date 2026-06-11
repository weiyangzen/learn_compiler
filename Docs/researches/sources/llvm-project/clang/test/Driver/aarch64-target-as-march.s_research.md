# Research: sources/llvm-project/clang/test/Driver/aarch64-target-as-march.s

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-target-as-march.s`
Purpose: checks how `-Wa,-march=` and `-Xassembler -march=` apply only to assembler inputs, how multiple values resolve, and how assembler `-march` is kept separate from compiler `-march`. Risk/study: key file for argument routing by input type and last-one-wins semantics.
