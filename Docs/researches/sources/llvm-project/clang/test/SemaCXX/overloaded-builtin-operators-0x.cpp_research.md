# Research: sources/llvm-project/clang/test/SemaCXX/overloaded-builtin-operators-0x.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overloaded-builtin-operators-0x.cpp`
Minimal C++11 regression confirming `char16_t` participates correctly in builtin `==` after user conversion. `X<char16_t>` is the only key symbol. Integration is builtin operator set construction for new character types.
