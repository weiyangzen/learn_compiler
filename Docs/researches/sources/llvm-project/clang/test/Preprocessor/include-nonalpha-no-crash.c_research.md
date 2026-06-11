# Research: sources/llvm-project/clang/test/Preprocessor/include-nonalpha-no-crash.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/include-nonalpha-no-crash.c`
Purpose: crash regression for non-file include operand `#include "./"`. Important symbols/configuration: expects file-not-found. Dependencies: include parser and filesystem lookup. Integration role: robustness against odd include strings. Risks: none beyond crash potential. Study notes: companion to no-suggest test.
