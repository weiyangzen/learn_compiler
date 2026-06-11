# Research: sources/llvm-project/clang/test/Analysis/gh-issue-89185.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/gh-issue-89185.c`
- Purpose: regression for GH-89185 on binding label addresses.
- Important symbols: `binding_to_label_loc`, `char *b = &&MyLabel`, dereference of `b`.
- Integration/risk notes: ensures the analyzer diagnoses dereferencing a label address and treats the path as fatal/unreachable afterward.
