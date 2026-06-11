# Research: sources/llvm-project/clang/test/CodeGenCXX/predefined-expr-cxx14.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/predefined-expr-cxx14.cpp`
C++14 and PCH coverage for `__func__`, `__FUNCTION__`, and `__PRETTY_FUNCTION__` in ordinary methods, templates, blocks, variadics, `decltype(auto)`, and `constexpr`. Dependencies include Blocks and PCH; risk is pretty-function spelling drift or serialization mismatch.
