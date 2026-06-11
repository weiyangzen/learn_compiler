# Research: sources/llvm-project/clang/test/SemaCXX/warn-inline-namespace-reopened-noninline-disable.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-inline-namespace-reopened-noninline-disable.cpp`
Purpose: verifies the warning group for reopening an inline namespace as non-inline, and that `-Wno-inline-namespace-reopened-noninline` suppresses it. The `SILENCE` macro makes this a pure warning-toggle test; integration is namespace redeclaration diagnostics, not runtime behavior.
