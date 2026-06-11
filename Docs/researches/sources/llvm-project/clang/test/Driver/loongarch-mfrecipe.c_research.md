# Research: sources/llvm-project/clang/test/Driver/loongarch-mfrecipe.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mfrecipe.c`
Purpose: tests boolean `-mfrecipe` / `-mno-frecipe` lowering to `-target-feature +/-frecipe` and IR feature strings. It also checks last-option-wins behavior by mixing both spellings in different orders. Integration role: small feature-toggle regression coverage for a LoongArch backend capability. Risk: only toggling is tested, not feature interactions.
