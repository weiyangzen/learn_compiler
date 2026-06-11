# Research: sources/llvm-project/clang/test/Parser/attr-availability-xcore.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/attr-availability-xcore.c`
Purpose: target-specific check that availability attribute message strings diagnose encoding prefixes even when `wchar_t` is 1 byte on XCore. It reuses the same `L"..."` and mixed-string cases as the generic test. Integration role is diagnostic portability across unusual targets.
