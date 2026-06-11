# Research: sources/llvm-project/clang/test/FixIt/unevaluated-strings.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/unevaluated-strings.cpp`
Purpose: C++2c fix-its removing encoding prefixes from unevaluated string literals in `static_assert`. Symbols/config: `L`, `u8`, `u`, `U` forms. Deps/integration: new standard rule enforcement. Risks/study: edit is deletion-only but prefix lengths differ.
