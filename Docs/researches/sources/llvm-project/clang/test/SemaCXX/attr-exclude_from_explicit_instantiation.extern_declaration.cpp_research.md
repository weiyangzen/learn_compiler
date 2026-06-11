# Research: sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.extern_declaration.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.extern_declaration.cpp`
Purpose: complementary test showing `extern template` does not suppress use-triggered instantiation of excluded members in the current TU. `Foo<Empty>` intentionally instantiates bad references to `Empty::invalid`. Integration role is nuanced extern-template behavior for excluded entities; study this with the previous file as a pair.
