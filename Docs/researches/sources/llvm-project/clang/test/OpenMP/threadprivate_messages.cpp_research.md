# Research: sources/llvm-project/clang/test/OpenMP/threadprivate_messages.cpp

Source group: `group-006017-1da0ca39465b`
Grouped report: `Docs/researches/groups/group-006017-1da0ca39465b_research.md`

## `sources/llvm-project/clang/test/OpenMP/threadprivate_messages.cpp`
- Purpose: negative/edge-case semantic test for `#pragma omp threadprivate`; `// RUN:` drives `clang_cc1` under both `-fopenmp` and `-fopenmp-simd`, with and without `-fnoopenmp-use-tls`, using `-verify` diagnostics on Apple x86_64.
- Important coverage: malformed pragmas, undeclared names, non-static/local/function targets, incomplete/reference/TLS/register variables, namespace/class scope rules, ambiguity, ordering rules, and “must precede references” checks across globals (`a`, `d`, `ns::m`, `o`), class statics (`TestClass::b`), locals in `main`, and templates.
- Integration role: locks parser/Sema behavior for OpenMP `threadprivate` and diagnostic wording/notes; risks are high brittleness to wording/scope-rule changes, but that is intentional. Study note: this file is mostly a taxonomy of forbidden storage-duration/scope combinations.
