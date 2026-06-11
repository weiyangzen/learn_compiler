# Research: sources/llvm-project/clang/test/ASTMerge/namespace/test.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/namespace/test.cpp`
Harness that verifies imported namespace alias usability (`TestAliasName::z`, `ContainsInline::z`) and successful instantiation of a dependent-base `using` scenario, while expecting one warning for conflicting `N3::z` types. Study note: it tests both semantic name lookup and ODR diagnostics together.
