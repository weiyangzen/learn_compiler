# Research: sources/llvm-project/clang/test/Analysis/inline-unique-reports.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inline-unique-reports.c`
Purpose: verifies plist deduplication/uniqueness behavior for identical inlined bugs at different call sites. The only important symbol is inline helper `bug(int *p)` plus callers `test_bug_1` and `test_bug_2`, which intentionally trigger the same null dereference twice. Dependency is plist output normalization under `core.NullDereference`. Study note: the regression surface is report identity generation, not null analysis itself.
