# Research: sources/llvm-project/clang/test/SemaCXX/attributed-auto-deduction.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attributed-auto-deduction.cpp`
Purpose: positive regression that `auto` return deduction still works when lambda/function declarators carry ARM `pcs("aapcs")` attributes, even with nested declarator parentheses. Integration role is parser + deduction interaction.
