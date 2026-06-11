# Research: sources/llvm-project/clang/test/OpenMP/target_device_omp_initial_invalid.c

Source group: `group-005922-e0c0a023fe42`
Grouped report: `Docs/researches/groups/group-005922-e0c0a023fe42_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_device_omp_initial_invalid.c`
- Purpose: positive regression test proving OpenMP 5.2+ accepts `omp_initial_device` and `omp_invalid_device` in `device(...)` clauses.
- Configuration: `RUN:` lines cover `-fopenmp`/`-fopenmp-simd` at 5.2 and `-fopenmp` at 6.0; `// expected-no-diagnostics`.
- Important symbols/configuration:
  - Local macro definitions: `#define omp_initial_device -1`, `#define omp_invalid_device -2`.
  - `foo(void)` and `main(void)` with literal and macro-based clause uses.
  - Directives covered: `target`, `target data`, `target enter data`, `target exit data`, `target update`.
- Dependency/integration role: validates Sema acceptance across multiple target-capable directives, not codegen.
- Notable edge case: `int dev = -3; #pragma omp target device(dev)` intentionally checks that non-constant expressions are not folded to their initializer during semantic validation.
- Risks: assumes the frontend treats these identifiers by value/spec rule rather than through predefined builtin symbols; if parsing or constant-evaluation policy changes, this test will expose it.
- Study notes: useful companion to the previous file because it defines the allowed cases that the negative test excludes.
