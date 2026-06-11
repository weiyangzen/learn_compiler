# Research: sources/llvm-project/clang/test/Index/USR/array-type.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/USR/array-type.cpp`
USR regression ensuring function template specializations with array parameter types `char[16]`, `char[32]`, and `char[64]` get distinct USRs. Dependency is `c-index-test core -print-source-symbols`; study note: array extent must participate in template specialization identity.
