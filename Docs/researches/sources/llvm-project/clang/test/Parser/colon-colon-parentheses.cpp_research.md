# Research: sources/llvm-project/clang/test/Parser/colon-colon-parentheses.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/colon-colon-parentheses.cpp`
Purpose: crash/regression test for malformed uses of `::` followed by parentheses. It spans declarations, expressions, member pointers, global-scope operator forms, and historical PR cases, all expecting `expected unqualified-id` rather than crashes. Integration role is parser recovery around scope-resolution tokens.
