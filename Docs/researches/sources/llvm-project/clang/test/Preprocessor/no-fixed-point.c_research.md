# Research: sources/llvm-project/clang/test/Preprocessor/no-fixed-point.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/no-fixed-point.c`
Purpose: ensures fixed-point predefined macros are absent unless `-ffixed-point` is enabled. Important config is running predefines dump for both C and C++. Integration role: checks absence of `__SFRACT_FBIT__`. Study note: this is a negative predefines test tied to ISO TR 18037 feature gating.
