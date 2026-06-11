# Research: sources/llvm-project/clang/test/OpenMP/loops_explicit_clauses_codegen.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/loops_explicit_clauses_codegen.cpp`
Codegen regression test for `omp for` and `omp simd` with `private`, `lastprivate`, `linear`, and `collapse`, covering both a global `k` and member `S::k`. Key checks are runtime entry points like `__kmpc_for_static_init_{4,8}`, `__kmpc_for_static_fini`, vector loop metadata `!llvm.access.group`, and whether final values are written back to `@k` or `this->k`. It integrates with Clang OpenMP lowering and PCH replay; the main risk is brittle FileCheck patterns tied to exact IR shape and integer-width choices in collapsed loops.
