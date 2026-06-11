# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-simple-main.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-simple-main.cpp`
Multi-TU/LTO-style test built by compiling the same source under `BASE_CODE`, `DERIVED_CODE`, and `MAIN_CODE`, then linking bitcode and checking vtable plus `__clang_vtable` debug members survive composition. It is especially integration-heavy because it spans separate compilation, optional file-scope symbols, and `llvm-link`; risk is duplicate/missing synthetic vtable members after linking.
