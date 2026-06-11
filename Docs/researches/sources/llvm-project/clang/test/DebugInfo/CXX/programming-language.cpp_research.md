# Research: sources/llvm-project/clang/test/DebugInfo/CXX/programming-language.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/programming-language.cpp`
Verifies how Clang chooses `DICompileUnit.language` across DWARF versions and C++ standards, intentionally keeping C++17/20 on `DW_LANG_C_plus_plus_14` for compatibility until newer encodings are broadly safe. This is a policy test, not a type emission test; the comments explain the consumer-compatibility tradeoff.
