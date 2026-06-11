# Research: sources/llvm-project/clang/test/FixIt/format.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/format.cpp`
Purpose: generic format fix-its for scoped enums and macro-wrapped `printf`. Symbols/config: `N::E`, `S::Type`, `FixedE : uint32_t`, `LOG(...)`. Deps/integration: format checker must see through macros and multiline argument layout. Risks/study: tests both format-string edits and argument casts, sometimes only one of them.
