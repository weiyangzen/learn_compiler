# Research: sources/llvm-project/clang/test/C/C99/digraphs.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/C/C99/digraphs.c`
Purpose: validates `<iso646.h>` macros and digraph token behavior in freestanding mode. Symbols/config: macros like `and`, `or`, `bitand`; digraph token pasting `%:%:` and stringizing `%:`. Deps/integration: system header availability plus preprocessor tokenization. Risks/study notes: includes one intentional logical-operator warning to prove diagnostic spelling remains understandable when alternative tokens are used.
