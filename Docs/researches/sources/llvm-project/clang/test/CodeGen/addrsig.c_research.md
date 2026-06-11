# Research: sources/llvm-project/clang/test/CodeGen/addrsig.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/addrsig.c`
Purpose: validates `.addrsig` assembly emission under `-faddrsig` and that only address-significant referenced globals are listed. Important symbols/config: extern arrays `g1/g2`, functions `f1/f2`, and assembly checks for `.addrsig_sym g1` but not `g2`; integration is codegen-to-assembly support for linker address-significance tables. Risks/study notes: reference kinds matter here: returning a symbol address must mark it significant, while value-only data access should not.
