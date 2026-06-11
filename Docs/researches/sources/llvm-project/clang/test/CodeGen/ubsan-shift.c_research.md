# Research: sources/llvm-project/clang/test/CodeGen/ubsan-shift.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-shift.c`
Purpose: tests classic shift sanitizers on mixed-width operands and nested shifts. `f1`-`f6` check exponent bounds and left-shift base overflow calculations after promotions; the risk is using the wrong IR bit width for either the shift count or overflow check.
