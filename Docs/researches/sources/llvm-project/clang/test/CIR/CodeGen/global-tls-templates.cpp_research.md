# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-tls-templates.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-tls-templates.cpp`
- Purpose: tests TLS variable templates instantiated for scalar and destructor-bearing types, including COMDAT/linkonce_odr guards and wrappers.
- Important symbols: template `tls_templ<T>`, instantiations `tls_templ<int>` and `tls_templ<CtorDtor>`, guards `_ZGV...`, wrappers `_ZTW...`, aliases `_ZTH...`, `uses()`.
- Dependencies/integration: exercises per-instantiation TLS init functions, guard checks, constructor call plus `__cxa_thread_atexit` for `CtorDtor`, and weak/linkonce linkage handling.
- Risks/study notes: comments call out COMDAT inconsistencies between CIR and classic codegen; useful for tracking ABI/linkage convergence.
