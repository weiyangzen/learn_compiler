# Research: sources/llvm-project/clang/test/Sema/Inputs/unused-expr-system-header.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/unused-expr-system-header.h`
Purpose: system-header macros that intentionally create unused-value patterns. Important macros are `POSSIBLY_BAD_MACRO`, `STATEMENT_EXPR_MACRO`, and `COMMA_MACRO_{1..4}`. Role: used to verify suppression rules for `-Wunused-value` when the pattern comes from a header macro.
