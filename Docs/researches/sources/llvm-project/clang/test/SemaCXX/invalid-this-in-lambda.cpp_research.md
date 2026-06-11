# Research: sources/llvm-project/clang/test/SemaCXX/invalid-this-in-lambda.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-this-in-lambda.cpp`
Purpose: rejects use of `this` in a lambda return type at namespace scope. Symbols/config: `decltype([]()->decltype(this) { }) a;`. Dependencies/integration: semantic context check for `this`. Risks/study: minimal but precise.
