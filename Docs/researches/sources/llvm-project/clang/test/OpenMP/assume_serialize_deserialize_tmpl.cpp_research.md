# Research: sources/llvm-project/clang/test/OpenMP/assume_serialize_deserialize_tmpl.cpp

Source group: `group-005843-0124c125f944`
Grouped report: `Docs/researches/groups/group-005843-0124c125f944_research.md`

## `sources/llvm-project/clang/test/OpenMP/assume_serialize_deserialize_tmpl.cpp`
- Purpose: module serialization test extended to templates, dependent clauses, `if constexpr`, and multiple assume clause kinds.
- Configuration: same split/module flow as above, then `-ast-dump-all | FileCheck`; checks both template declarations and implicit instantiations.
- Important symbols: `foo<int N>(int)` with `holds(y == N)`; `bar<bool B>(int*)` with branch-specific `no_openmp` and `contains(target, parallel) absent(loop)` assumes; instantiations `foo<5>`, `bar<true>`, `bar<false>`.
- Dependencies: module serialization, template instantiation, `if constexpr` in C++20, OpenMP clause AST classes `OMPNo_openmpClause`, `OMPContainsClause`, `OMPAbsentClause`.
- Integration role: verifies assume directives are preserved both on template patterns and on instantiated functions emitted after import.
- Risks: coverage is branch-specific but shallow; it does not test failure modes when only one branch is instantiated or when assumptions contain more complex expressions.
- Study notes: the explicit `CHECK` blocks for both template and implicit instantiation nodes make this a good reference for how assume metadata duplicates across specialization boundaries.
