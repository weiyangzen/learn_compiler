# Research: sources/llvm-project/clang/test/SemaCXX/void-argument.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/void-argument.cpp`
Purpose: checks the rule that `void` may appear only as the first and sole parameter in a parameter list. Symbols are `fun`, `foo`, `bar`, and `S::S`; integration role is straightforward parameter-list semantic validation. Study note: coverage includes regular functions, varargs, and constructors.
