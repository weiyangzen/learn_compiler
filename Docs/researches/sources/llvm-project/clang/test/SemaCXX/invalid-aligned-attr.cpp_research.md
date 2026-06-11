# Research: sources/llvm-project/clang/test/SemaCXX/invalid-aligned-attr.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-aligned-attr.cpp`
Purpose: crash-regression for an invalid `alignas` argument with follow-on `alignof(Foo)`. Symbols/config: `struct alignas(invalid()) Foo {};` and `constexpr int k = alignof(Foo);`. Dependencies/integration: both recovery-AST and normal modes are exercised. Risks/study: important because attribute parsing failure should not poison later layout queries.
