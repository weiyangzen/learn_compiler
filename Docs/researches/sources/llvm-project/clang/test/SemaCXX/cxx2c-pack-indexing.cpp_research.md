# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-pack-indexing.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-pack-indexing.cpp`
- Purpose: main semantic test suite for pack indexing on type packs, value packs, expression packs, aliases, and constraints.
- Important symbols: invalid non-pack cases; `invalid_indexes`; `check_ice`; `splice::Splice`; many GH regression namespaces for aliasing, NTTP packs, requires-clauses, and dependent return types.
- Dependencies/configuration: `-std=c++2c`, `-verify`.
- Integration role: central coverage for bounds checking, constant-expression requirements on indices, deduced expression type/value category, and integration with templates/concepts.
- Risks/study notes: `decltype(p...[0])` and alias templates are useful for understanding type propagation; many failures are about index validity during instantiation rather than parsing.
