# Research: sources/llvm-project/clang/test/Parser/cxx2a-constrained-template-param-with-partial-id.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2a-constrained-template-param-with-partial-id.cpp`
- Purpose: constrained template-parameter parsing when the concept-id is only partially specified.
- Key items: `C1`, `ns::C2`, invalid `template<C1 T>`, valid `template<C1<0> T>`, pack forms.
- Role / risks / notes: clarifies that missing concept arguments are diagnosed at parameter parsing time.
