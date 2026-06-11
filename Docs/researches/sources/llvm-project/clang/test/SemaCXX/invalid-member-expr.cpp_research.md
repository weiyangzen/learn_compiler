# Research: sources/llvm-project/clang/test/SemaCXX/invalid-member-expr.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-member-expr.cpp`
Purpose: parser/Sema recovery test for invalid member-access suffixes like `.int`, destructor on builtins, malformed `operator` names, and some secondary range/minmax-related crashes. Symbols/config: `X`, namespaces `test3` and `rdar11293995`, plus local `initializer_list`/`minmax` scaffolding. Dependencies/integration: covers token classification after `.`/`->` and a few unrelated crash regressions. Risks/study: this file is heterogenous; the first two functions are the core member-expression parser checks.
