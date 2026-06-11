# Research: sources/llvm-project/clang/test/SemaCXX/extern-c.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/extern-c.cpp`
Purpose: broad semantic coverage for `extern "C"` linkage in C++, especially redeclaration, scope crossing, symbol kind conflicts, overloadability, ADL/name lookup, and ill-formed but accepted extensions. Symbols/config: many namespace-scoped scenarios (`test1`-`test5`, `linkage::*`, `tag_hiding`, `PR35697`, `PR46859`), plus `__attribute__((overloadable))` and expected diagnostics for linkage conflicts. Dependencies/integration: this is a pure front-end `-verify` test stressing language-linkage bookkeeping, redeclaration matching, and diagnostic quality. Risks/study: several comments explicitly note accepted extensions and imperfect diagnostics, so this file doubles as a behavior lock for non-standard compatibility decisions.
