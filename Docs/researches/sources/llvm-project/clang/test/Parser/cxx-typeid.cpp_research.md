# Research: sources/llvm-project/clang/test/Parser/cxx-typeid.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-typeid.cpp`
- Purpose: sanity test for `typeid` syntax.
- Key items: `typeid(int)`, `typeid(0)`, malformed `typeid 1`.
- Role / risks / notes: minimal parser coverage; note fake `std::type_info` forward declaration to avoid headers.
