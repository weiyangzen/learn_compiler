# Research: sources/llvm-project/clang/test/C/C99/Inputs/nested-include.h

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/C/C99/Inputs/nested-include.h`
Purpose: recursive include helper for translation-limit tests. Symbols/config: `#if __COUNTER__ < 15` and `#include __FILE__`. Deps/integration: relies on `__COUNTER__` and textual self-inclusion. Risks/study notes: extremely order-sensitive; surrounding tests must avoid incrementing `__COUNTER__` before inclusion.
