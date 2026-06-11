# Research: sources/llvm-project/clang/test/OpenMP/distribute_firstprivate_messages.cpp

Source group: `group-005851-14ed9cf83ee0`
Grouped report: `Docs/researches/groups/group-005851-14ed9cf83ee0_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_firstprivate_messages.cpp`
Purpose: semantic/diagnostic test for invalid and edge-case uses of `firstprivate` on `#pragma omp distribute`, under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration:
- `RUN:` uses `-verify` so `expected-error`, `expected-warning`, and `expected-note` comments define the test oracle.
- Helper types are constructed to trigger specific diagnostics:
  - `S1` is incomplete.
  - `S2` is copyable but non-trivially copyable, used for mapping warnings.
  - `S3` has no usable copy from `const`, forcing constructor resolution failures.
  - `S4`/`S5` have inaccessible constructors.
  - `S6` is a simple valid class case.
- `h` is `#pragma omp threadprivate(h)` to test rejection of threadprivate/thread-local `firstprivate`.
- `omp_default_mem_alloc` is declared so malformed `allocate(...)` clause parsing can be tested.

Dependencies:
- Clang’s OpenMP parser, semantic analysis, C++ overload resolution, type completeness checks, and `-verify` diagnostic matching.
- Normal C++ rules are intentionally combined with OpenMP clause rules to test interaction points.

Integration role:
- Acts as a front-end regression suite for clause parsing and semantic enforcement before codegen.
- Covers malformed syntax, non-variable expressions, incomplete types, inaccessible or invalid copy construction, non-shared variables, conflicts with `private`/`lastprivate`/`reduction`, loop-index restrictions, arrays, references, statics, and threadprivate data.

Risks:
- Diagnostic wording is part of the contract here; even message text changes can break the test.
- Some warnings are target-mapping-specific (“not trivially copyable and not guaranteed to be mapped correctly”), so changes in OpenMP mapping policy may require coordinated updates.
- Dense multi-error directives make failure triage harder because one parser change can shift several downstream diagnostics.

Study notes:
- This file is best read as a catalog of invalid `firstprivate` cases rather than executable logic.
- The most important semantic rule clusters are:
  - syntax shape of `firstprivate(...)`
  - “must name a variable”
  - “must be shared”
  - incompatibility with `private`, `lastprivate`, `reduction`, and loop iteration variables
  - copyability/completeness requirements for class and array types.
