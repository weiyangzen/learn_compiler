# Research: sources/llvm-project/clang/test/Modules/macros2.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/macros2.c`
Purpose/role: companion to `macros.c` that imports the same modules in a different order to check order-dependent macro winners and diagnostics. Important symbols/configuration: starts with `@import macros_other; @import macros_top; @import macros_right; @import macros_left;`, later imports `macros_right.undef` and `macros_top.c`; checks ambiguity and preserved/removed macros. Dependencies/integration: same `%S/Inputs` macro modules, but different import sequence. Risks/study notes: confirms macro precedence is import-order sensitive in controlled ways.
