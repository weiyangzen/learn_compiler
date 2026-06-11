# Research: sources/llvm-project/clang/test/CodeGen/vecshift.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vecshift.c`
Purpose: extensive vector-shift lowering coverage for vector-size and ext-vector types. Globals of many vector element widths plus `foo` exercise scalar splats, trunc/zext of shift counts, vector-vector shifts, and compound assignments; risk is incorrect element-type conversion for shift amounts.
