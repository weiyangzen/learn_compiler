# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-late-parsed-off.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-late-parsed-off.c`
Purpose: demonstrates the effect of enabling or disabling experimental late parsing for `sized_by` in declaration position. Under `NEEDS_LATE_PARSING`, `buf __sized_by(count)` before `count` fails; otherwise the reordered declaration succeeds, making this a focused parser-timing regression.
