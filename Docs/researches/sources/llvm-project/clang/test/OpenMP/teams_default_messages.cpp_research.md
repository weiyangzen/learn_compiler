# Research: sources/llvm-project/clang/test/OpenMP/teams_default_messages.cpp

Source group: `group-005985-10f394281e56`
Grouped report: `Docs/researches/groups/group-005985-10f394281e56_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_default_messages.cpp`

- Purpose: semantic diagnostics test for invalid and version-gated `default(...)` usage on `#pragma omp teams`.
- Important symbols:
  - `main(int argc, char **argv)` contains all negative cases.
  - `x` and internal-linkage `y` are used to test explicit data-sharing diagnostics under `default(none)`, `default(firstprivate)`, and `default(private)`.
  - `foo()` is a dummy statement target.
- Dependencies/configuration:
  - `-verify` drives expected parser/semantic errors.
  - Runs under OpenMP 5.0 and 5.1, with and without `-fopenmp-simd`.
  - `OMP51` gates newer accepted keywords: `firstprivate` and `private` in `default(...)`.
- Integration role: parser/semantic regression coverage for clause syntax, duplicate-clause rejection, version checks, and data-sharing enforcement on `teams`.
- Risks:
  - Coupled to exact diagnostic wording.
  - Version-specific behavior is easy to regress when updating OpenMP clause tables.
  - Nested `target`/`teams`/`parallel` cases can fail for either parsing or sharing-rule reasons, so failures may be noisy.
- Study notes:
  - Invalid forms tested: missing `(`, empty `default()`, bad token `x`, missing `)`, duplicate `default`.
  - `default(none)` on `teams` requires explicit data-sharing for `argc`, even inside nested `parallel default(shared)`.
  - `if(...)` is intentionally rejected on `teams`.
  - In `OMP51`, `default(firstprivate)` and `default(private)` parse, but globals `x`/`y` still require explicit attributes in this context.
