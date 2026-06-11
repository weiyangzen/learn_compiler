# Research: sources/llvm-project/clang/test/FixIt/typo-using.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/typo-using.cpp`
Purpose: typo-correction tests for `using` and `using typename` declarations across namespace/member/type/value cases. Symbols/config: multiple `using_suggestion_*` namespaces. Deps/integration: name lookup and diagnostic suggestion engine. Risks/study: distinguishes missing member vs dropped scope specifier suggestions.
