# Research: sources/llvm-project/clang/test/CoverageMapping/mcdc-system-headers.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-system-headers.cpp`
Purpose: validates MC/DC behavior for macros defined in a self-included synthetic system header, with and without `-mllvm -system-headers-coverage`. Important symbols are `CONST`, `EXPR1`, `EXPR2`, `func0/1/2`, and the `W_SYS`/`X_SYS` check-prefix split; integration is with system-header filtering in coverage mapping. Study note: the file demonstrates how expansion regions collapse back to user-file branches when system-header coverage is disabled.
