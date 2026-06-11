# Research: sources/llvm-project/clang/test/Format/disable-format.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/disable-format.cpp`
Purpose: checks `-style=none` leaves input untouched. Symbols/config: one intentionally misformatted declaration. Deps/integration: style parser and no-op mode. Risks/study: important guard against unintended formatting when disabled.
