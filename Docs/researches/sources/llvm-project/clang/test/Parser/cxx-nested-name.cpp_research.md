# Research: sources/llvm-project/clang/test/Parser/cxx-nested-name.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-nested-name.cpp`
- Purpose: no-diagnostics sanity test for `<` comparison next to nested-name-specifier/template-id syntax.
- Key items: `binary_operator::N::A<int>::y`, `f(int x) { (void)(x < N::A<int>::y); }`.
- Role / risks / notes: ensures parser does not over-eagerly treat `<` as template-argument start in expression context.
