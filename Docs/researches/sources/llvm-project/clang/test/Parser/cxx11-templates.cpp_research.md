# Research: sources/llvm-project/clang/test/Parser/cxx11-templates.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx11-templates.cpp`
- Purpose: checks C++11 template grammar additions and pack placement diagnostics, including illegal templated `static_assert`.
- Key items: top-level/member `static_assert` templates, namespace `Ellipsis` with `f/g/h/i/j`.
- Role / risks / notes: strong study file for parameter-pack declaration grammar and misleading `...` placements that turn into varargs.
