# Research: sources/llvm-project/clang/test/SemaCXX/identical-type-primary-partial-specialization.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/identical-type-primary-partial-specialization.cpp`
Purpose: rejects a partial specialization that does not actually specialize anything and instead duplicates the primary template. Symbols/config: primary template `S<decltype(auto) a>` and invalid `struct S<a>`. Dependencies/integration: simple template-declaration correctness test across C++17/C++20. Risks/study: note both diagnostics matter: “does not specialize any template argument” and plain redefinition.
