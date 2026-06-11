# Research: sources/llvm-project/clang/test/SemaCXX/illegal-member-initialization.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/illegal-member-initialization.cpp`
Purpose: checks diagnostics for constructors that fail to initialize reference/const members and ensures parser recovery after an unknown member type in an initializer list. Symbols/config: structs `A`, `B`, `X`, and `foo` with bad member `foo_t a`. Dependencies/integration: constructor-initialization semantic test with note locations on each required member. Risks/study: the `foo_t` case exists mainly to ensure Clang does not cascade a bogus extra error from the initializer syntax.
