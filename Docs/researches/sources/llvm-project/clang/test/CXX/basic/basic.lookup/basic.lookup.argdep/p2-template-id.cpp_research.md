# Research: sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-template-id.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-template-id.cpp`
Purpose: validates ADL for function calls involving template-id argument types and overloaded function pointers. Important symbols: `N1::X`, `N2::Y<T>`, `N1::f`, global overload set `g`, and `N1::h`. Dependencies/integration: Sema ADL across template specialization arguments. Risks/study notes: intentionally `expected-no-diagnostics`; a compact positive-only sanity test.
