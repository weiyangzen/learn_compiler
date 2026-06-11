# Research: sources/llvm-project/clang/test/Driver/arm-target-as-mthumb.s

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-target-as-mthumb.s`
Purpose: ensures plain `-mthumb` does not alter assembler triples, but assembler-directed `-Wa,-mthumb` / `-Xassembler -mthumb` does for assembly input only. Integration role: covers mode selection separation between compiler and assembler stages.
