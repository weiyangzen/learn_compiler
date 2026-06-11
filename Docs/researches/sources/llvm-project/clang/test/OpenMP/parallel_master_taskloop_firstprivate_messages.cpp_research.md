# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_firstprivate_messages.cpp

Source group: `group-005900-80cea364f828`
Grouped report: `Docs/researches/groups/group-005900-80cea364f828_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_firstprivate_messages.cpp`
Purpose: Negative/diagnostic coverage for `firstprivate` on `#pragma omp parallel master taskloop`, plus a few accepted cases. It checks parse errors, semantic restrictions, constructor accessibility, incomplete types, threadprivate restrictions, loop-variable rules, reduction conflicts, allocator warnings, and array/static/reference edge cases.

Important symbols/configuration: `S1` through `S6` are crafted type probes: incomplete type (`S1`), copyable const object (`S2`), copy-ctor mismatch with const (`S3`), private copy ctor (`S4`, `S5`), and valid copyable type (`S6`). `h` and `A::x`/`B::x` are `threadprivate` cases. `foomain<I,C>` template ensures diagnostics also fire through instantiation, culminating in `foomain<S4, S5>` from `main`. The file is compiled under both `-fopenmp` and `-fopenmp-simd` with `-verify` and `-Wuninitialized`, so expected warnings/errors are part of the test oracle.

Dependencies/integration role: This is a Clang parser/sema regression test, not a runtime/codegen test. It depends on the `-verify` expected-diagnostics mechanism and on OpenMP semantic rules enforced by the frontend. It also exercises interplay between OpenMP clauses (`allocate`, `private`, `shared`, `lastprivate`, `reduction`, `firstprivate`) and C++ object model rules around copy constructors and access control.

Risks: Diagnostic wording is tightly asserted, so parser or wording refactors can require broad updates. Some cases intentionally stack multiple malformed clauses in one pragma, which is good for coverage but makes failures harder to localize. Template-instantiated errors can also become noisy if surrounding diagnostics change order.

Study notes: This file is best read as a rule catalog. The main accepted cases are plain scalars, static variables, some arrays (`ba`, `da`), references resolving to eligible storage, and copyable user types like `S3 m` or `S6 n`. The main rejected buckets are malformed clause syntax, non-variables/expressions, incomplete/threadprivate objects, inaccessible or invalid copy construction, conflicts with `private`/`reduction`, and illegal use of the associated loop iteration variable.
