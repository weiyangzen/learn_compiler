# Research: sources/llvm-project/clang/test/Parser/cxx-declarator-attribute-crash.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-declarator-attribute-crash.cpp`
- Purpose: crash/regression test for malformed declarator plus attribute sequence `[][[h]]l`.
- Key items: stacked expected diagnostics for brackets/type specifier/unknown attribute/array definition.
- Role / risks / notes: guards parser recovery when attribute syntax appears in an impossible declarator position.
