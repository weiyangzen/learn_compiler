# Research: sources/llvm-project/clang/test/Sema/format-strings-nonnull.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-nonnull.cpp`
Purpose: C++ counterpart for non-null format checking, especially `__null` and C linkage declarations. Important symbols/config: `EXTERN_C`, small `printf`/`scanf` subset, `vfprintf(__null, ...)`, and a single `-Wnonnull` `RUN`; integration role is confirming C++ null literal handling matches Sema expectations; risk/study note: this intentionally tests both format-string and `FILE *` nullability.
