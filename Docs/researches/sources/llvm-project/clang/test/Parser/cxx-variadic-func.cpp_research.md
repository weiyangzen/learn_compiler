# Research: sources/llvm-project/clang/test/Parser/cxx-variadic-func.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-variadic-func.cpp`
- Purpose: variadic function parser tests, including ambiguous `int(... )`, default args with pack expansions, and GH153445.
- Key items: `f(...)` local declaration warning, invalid `h(int n..., int m);`, `S::f/g`, `S2::f`.
- Role / risks / notes: parser must distinguish C-style varargs from pack expansions and default-arg ellipsis corner cases.
