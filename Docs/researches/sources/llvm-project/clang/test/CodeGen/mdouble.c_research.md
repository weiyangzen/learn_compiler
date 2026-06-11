# Research: sources/llvm-project/clang/test/CodeGen/mdouble.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mdouble.c`
Purpose: confirms AVR `-mdouble=32|64` changes the C `double` type model. Key symbols/config: global `double x`, `sizeof(x)`, and checks for `double` vs `float` plus size `8` vs `4`; integration role is target type-lowering coverage; study note is this option rewrites the language-level meaning of `double`, not just codegen mode bits.
