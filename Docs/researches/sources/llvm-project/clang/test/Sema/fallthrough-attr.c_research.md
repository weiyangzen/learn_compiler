# Research: sources/llvm-project/clang/test/Sema/fallthrough-attr.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/fallthrough-attr.c`
Language-mode-specific test for suggested fallthrough annotation spelling. `fallthrough_attribute_spelling` intentionally falls through once, then uses `__attribute__((fallthrough))`; the expected note differs between C2x (`[[fallthrough]]`) and earlier modes. Integration role is warning fix-it guidance, not fallthrough semantics themselves.
