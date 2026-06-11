# Research: sources/llvm-project/clang/test/CodeGen/ubsan-shift-bitint.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-shift-bitint.c`
Purpose: validates shift-exponent UBSan logic for `_BitInt` widths, especially truncated exponent values and literal folding. Symbols `test_left/right_*` show unsigned and signed exponent forms; risk is false positives/negatives caused by re-extending exponents to the wrong width.
