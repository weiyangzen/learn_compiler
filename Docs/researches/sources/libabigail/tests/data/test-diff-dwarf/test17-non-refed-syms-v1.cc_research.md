# Research: sources/libabigail/tests/data/test-diff-dwarf/test17-non-refed-syms-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test17-non-refed-syms-v1.cc`
Adds assembler-defined global function `bar` with no debug-info reference. Purpose is non-referenced symbol handling: symbol table says it exists, DWARF does not. Risk: tools can accidentally drop or misclassify such symbols.
