# Research: sources/llvm-project/clang/test/CodeGen/sanitize-blocks.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-blocks.c`
Purpose: regression/placeholder for sanitizer interaction with Apple blocks and `returns-nonnull-attribute`. Important symbols are block global `getString`, `TheString`, and internal block invoke function; comment notes the feature is not actually supported yet. Dependencies are `-fblocks` and returns-nonnull sanitizer trap mode; integration role is mainly to make sure block lowering still compiles and exposes the internal invoke symbol. Risk/study notes: the explicit TODO means behavior is intentionally incomplete.
