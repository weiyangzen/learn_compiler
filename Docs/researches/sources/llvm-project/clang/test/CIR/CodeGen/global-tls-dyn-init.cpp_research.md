# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-tls-dyn-init.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-tls-dyn-init.cpp`
- Purpose: tests dynamic initialization of thread-local class objects, references to TLS objects, wrapper/alias generation, and thread-local destructor registration.
- Important symbols: `CtorDtor`, `tls_cd`, `tls_cd_dyn`, `tls_cd_ref`, `tls_cd_dyn_not_used`, guard `__tls_guard`, init hub `__tls_init`, wrappers `_ZTW*`, aliases `_ZTH*`.
- Dependencies/integration: exercises CIR `tls_dyn` globals with `dyn_tls_refs`, per-variable init helpers, `__cxa_thread_atexit`, and wrapper-based access in `uses()`.
- Risks/study notes: this is one of the more ABI-heavy tests. It also highlights classic-codegen differences: OGCG often uses globals directly where CIR/LLVM use `llvm.threadlocal.address`.
