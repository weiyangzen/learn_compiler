# Research: sources/llvm-project/clang/test/Parser/cxx1z-nested-namespace-definition.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx1z-nested-namespace-definition.cpp`
- Purpose: covers nested namespace definition syntax, extension warnings in older modes, and invalid `inline namespace goo::bar`.
- Key items: `foo1::foo2::foo3`, `goo::bar`, traditional `bar1/bar2/bar3`.
- Role / risks / notes: parser + fix-it coverage for rewriting nested namespaces in pre-C++17 modes.
