# Research: sources/llvm-project/clang/test/CIR/CodeGen/replace-global.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/replace-global.cpp`
Purpose: regression test for replacing globals that are referenced by other global initializers and constant expressions, including multi-index `global_view` cases. Important symbols are `gS`, `ptrToS`, constructor `R`, `gSMulti`, and `ptrToElement = &gSMulti.arr[5]`. Integration role: this validates that CIR can rebuild `global_view` references correctly when a previously created placeholder global is replaced by the definition. Risks/study notes: the multi-index view is the subtle case; losing indices or rebasing them incorrectly would silently mispoint the constant.
