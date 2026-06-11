# Research: sources/llvm-project/clang/test/FixIt/no-fixit.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/no-fixit.cpp`
Purpose: negative test asserting certain diagnostics intentionally have no fix-it. Symbols/config: malformed template-template parameter, unqualified member address, deleted destructor via pointer. Deps/integration: parseable-fixits output must stay empty. Risks/study: guards against unsafe over-eager suggestions.
