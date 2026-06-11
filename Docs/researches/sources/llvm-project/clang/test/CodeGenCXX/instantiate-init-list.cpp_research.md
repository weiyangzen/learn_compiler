# Research: sources/llvm-project/clang/test/CodeGenCXX/instantiate-init-list.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/instantiate-init-list.cpp`
- Purpose: verifies template constructor instantiation can emit a local static with a function-pointer initializer.
- Important symbols/config: `struct F { void (*x)(); };`, `G()`, template class `A<T>::A()` containing `static F f = { G };`, global `A<int> a`.
- Dependencies/integration: compile-only with `-verify`.
- Risks/study notes: small regression around static local initialization in templated constructors.
