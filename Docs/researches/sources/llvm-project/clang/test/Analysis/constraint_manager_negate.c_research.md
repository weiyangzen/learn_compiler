# Research: sources/llvm-project/clang/test/Analysis/constraint_manager_negate.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/constraint_manager_negate.c`
Tests unary negation reasoning over signed and unsigned ranges, including `INT_MIN`, midpoint unsigned values, and symbolic expressions. Important macros define exact boundary constants; the analyzer must model two’s-complement wrap behavior correctly. Study note: these are range-transfer tests, not frontend overflow warnings.
