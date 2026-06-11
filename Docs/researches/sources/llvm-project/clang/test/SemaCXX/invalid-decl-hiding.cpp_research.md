# Research: sources/llvm-project/clang/test/SemaCXX/invalid-decl-hiding.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-decl-hiding.cpp`
Purpose: tests name-hiding behavior when invalid declarations share names with classes or imported symbols. Symbols/config: `Test1`-`Test5`, namespaces `Test3a`/`Test3b`, invalid base `NoSuchType`, and function/class name collisions. Dependencies/integration: semantic lookup rules under partially-invalid declarations. Risks/study: important distinction: some invalid declarations still hide, others do not if the declaration never successfully establishes the value/type binding.
