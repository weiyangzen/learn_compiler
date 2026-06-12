# Research: sources/gcc/libgomp/testsuite/libgomp.c/places-10.c

## Purpose
Self-checking libgomp testsuite case for place-partitioning / proc-bind behavior exposed through the runtime environment. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_display_env`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- The control path is mostly linear, with correctness determined by postcondition checks after the interesting OpenMP-enabled statements run.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`.
- Runtime entry points: `omp_display_env`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-set-target-env-var OMP_PLACES "numa_domains(1)" } */`.

## Integration Points
- libgomp-facing coverage: runtime environment reporting and `OMP_PLACES` parsing.
- The test also integrates with the harness through environment injection, so runtime parsing of variables such as `OMP_PLACES` becomes part of the contract.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- Harness directives present: `/* { dg-set-target-env-var OMP_PLACES "numa_domains(1)" } */`.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
