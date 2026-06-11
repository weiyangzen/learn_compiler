# Research: sources/llvm-project/clang/test/OpenMP/driver.c

Source group: `group-005867-c8158abc542a`
Grouped report: `Docs/researches/groups/group-005867-c8158abc542a_research.md`

## `sources/llvm-project/clang/test/OpenMP/driver.c`
- Purpose: driver/preprocessor test for OpenMP version macro selection and forwarding of `-fnoopenmp-use-tls`.
- Important symbols/configuration: `-###` checks for `-cc1` arguments, `CHECK-DEFAULT`, `CHECK-NO-TLS`, and `_OPENMP` mappings for versions 3.1, 4.0, 4.5, 5.0, 5.1/default, 5.2, and 6.0.
- Dependencies: clang driver option translation, preprocessor macro definitions, and the distinction between `-fopenmp` and `-fopenmp-simd`.
- Integration role: ensures `-fopenmp` emits the standard `_OPENMP` macro, invalid/legacy version inputs fall back to default behavior where intended, and `-fopenmp-simd` alone does not define `_OPENMP`.
- Risks: default-version policy changes will ripple through many checks. The comments and first RUN line mention TLS behavior in a slightly confusing way; the assertions are the source of truth.
- Study notes: this file is a compact reference for Clang’s `_OPENMP` date-code mapping.
