# Research: sources/llvm-project/clang/test/Parser/cxx-using-declaration.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-using-declaration.cpp`
- Purpose: parser/lookup coverage for `using` declarations, template specialization misuse, shadowed tags, and inherited member overloads.
- Key items: namespace `A`, `using typename A::SA`, class `D : B`, `using E::funcE<int>`, `ShadowedTagNotes`.
- Role / risks / notes: combines parser acceptance with name lookup ambiguities; the comment on `SA x` marks a known handling gap.
