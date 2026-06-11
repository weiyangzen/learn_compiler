# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_firstprivate_messages.cpp

Source group: `group-005989-fc584ac480cc`
Grouped report: `Docs/researches/groups/group-005989-fc584ac480cc_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_firstprivate_messages.cpp`
Purpose: negative parser/semantic test for `teams distribute firstprivate`, using `-verify` to lock down diagnostics.

Important symbols/configuration:
- `RUN:` lines test both `-fopenmp` and `-fopenmp-simd`.
- Helpers/types are deliberately shaped to trigger errors: incomplete `S1`, copy-restricted `S3`, inaccessible constructors in `S4`/`S5`, simple `S6`, and `#pragma omp threadprivate(h)`.
- `expected-error`, `expected-warning`, and `expected-note` annotations define the intended diagnostics.

Dependencies and integration role:
- Depends on Clang’s OpenMP parser, semantic analysis, C++ type system, copy-constructor accessibility/constness rules, and uninitialized-variable analysis.
- Acts as conformance/regression coverage for clause parsing and data-sharing legality on `target teams distribute`.

Behavior being verified:
- Syntax failures: missing `(`, empty clause, missing expressions, trailing commas.
- Non-variable operands rejected: conditional expressions, `argv[1]`, type name `S1`.
- `allocate(...)` parsing interaction is checked on the same directive.
- Semantic failures: incomplete type firstprivate (`a`/`S1`), unusable copy construction (`c`, `ca`), threadprivate variable `h`, and conflicting data-sharing attributes (`private`, `lastprivate`, loop induction variable).
- Warning path: uninitialized local `fp` used in `firstprivate(fp)`.
- Positive coverage is mixed in for accepted cases like `ba`, `z`, `da`, `S2::S2s`, `S2::S2sc`, and reference `j`.

Risks:
- Diagnostic text is exact and fragile to wording changes.
- Some cases intentionally rely on multiple simultaneous notes/errors; parser recovery changes can shift counts or note locations.
- `foobool` and some class definitions mainly exist as semantic scaffolding, so future cleanup can accidentally remove coverage.

Study notes:
- This file is best read as a catalog of `firstprivate` eligibility rules for OpenMP in C++.
- The key semantic themes are “must name a variable”, “type must be complete/copyable”, and “must not conflict with predetermined or explicitly assigned data-sharing attributes.”
