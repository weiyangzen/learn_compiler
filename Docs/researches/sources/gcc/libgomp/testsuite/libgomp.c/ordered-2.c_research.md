# Research: sources/gcc/libgomp/testsuite/libgomp.c/ordered-2.c

## Purpose
Trivial test of ordered.. In practice the file exercises ordered-region serialization rules with direct value checks or process termination on mismatch.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_set_dynamic`.
- State carriers in the test body: top-level state `static int next;`; `static int CHUNK, NTHR;`.

## Control Flow
- Top-level function definitions in source order: `clean_data`, `set_data`, `test`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- The control path is mostly linear, with correctness determined by postcondition checks after the interesting OpenMP-enabled statements run.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`, `<string.h>`, `<assert.h>`, `"libgomp_g.h"`.
- Runtime entry points: `omp_set_dynamic`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-require-effective-target sync_int_long } */`.

## Integration Points
- Target gating matters here: the file is only meaningful when the requested runtime or ISA feature is available.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- Harness directives present: `/* { dg-require-effective-target sync_int_long } */`.
- The runtime oracle is embedded in `clean_data`, `set_data`, `test`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
