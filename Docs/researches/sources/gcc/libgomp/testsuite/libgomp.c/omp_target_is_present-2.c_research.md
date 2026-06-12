# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp_target_is_present-2.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp requires self_maps`.

## Control Flow
- OpenMP execution path: `#pragma omp requires self_maps`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `"omp_target_is_present.c"`.
- DejaGnu harness directives constrain execution/build mode: `// { dg-do run }`.

## Integration Points
- libgomp-facing coverage: target presence queries and device mapping visibility.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.

## Test/Build Signals
- Harness directives present: `// { dg-do run }`.
- OpenMP `requires` clauses further narrow valid execution environments: `#pragma omp requires self_maps`.
- Key OpenMP directives under test: `#pragma omp requires self_maps`.
