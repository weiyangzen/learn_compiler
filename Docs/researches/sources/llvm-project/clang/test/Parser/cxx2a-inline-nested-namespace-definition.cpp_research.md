# Research: sources/llvm-project/clang/test/Parser/cxx2a-inline-nested-namespace-definition.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2a-inline-nested-namespace-definition.cpp`
- Purpose: validates C++20 inline nested namespace definitions and related compatibility warnings/errors.
- Key items: invalid `namespace inline foo1::...`, invalid `inline namespace foo4::...`, valid reopened `valid1::valid2::inline valid3::...`.
- Role / risks / notes: good reference for placement of `inline` within nested namespace chains and reopen warnings.
