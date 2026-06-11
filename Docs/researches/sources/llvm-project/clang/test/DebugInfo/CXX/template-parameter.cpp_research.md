# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-parameter.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-parameter.cpp`
Verifies DWARF5 template parameter metadata for defaulted type/value/template-template parameters, including C++17 `bool` representation changes and C++20 floating/pointer NTTPs. Important symbols are `foo`, `baz`, `nttp`, locals `f1`/`f2`/`b1`/`b2`, and the `defaulted: true` bits; this guards correct rendering of canonical/defaulted template arguments.
