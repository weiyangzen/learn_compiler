# Research: sources/llvm-project/clang/test/DebugInfo/CXX/var-template-partial-spec.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/var-template-partial-spec.cpp`
Regression test for partial specialization of a variable template inside `B`, mainly ensuring class debug info still emits a sane empty element list. It is a stability case around variable-template partial specialization semantics.
