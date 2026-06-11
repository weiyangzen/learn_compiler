# Research: sources/llvm-project/clang/test/Preprocessor/microsoft-header-search.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/microsoft-header-search.c`
Purpose: positive test for Microsoft header search compatibility warnings. Important config is `-I%S/Inputs/microsoft-header-search -fms-compatibility`; the only source line is an include of `include1.h`, with expectations attached to files in `Inputs/`. Integration role: validates both “successfully included using Microsoft header search rules” and non-portable-resolution warnings. Study note: behavior is driven by the included fixture tree, not content in this file.
