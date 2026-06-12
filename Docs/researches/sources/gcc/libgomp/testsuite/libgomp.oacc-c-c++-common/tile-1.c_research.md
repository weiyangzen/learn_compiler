# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/tile-1.c

## Purpose
Validates OpenACC `tile` clause lowering across gang, worker, and vector dimensions by recording which parallel-level IDs execute each iteration and checking the resulting usage distribution.

## Important APIs/Data Structures
Key helpers are `place()`, which queries `__builtin_goacc_parlevel_id` for `GOMP_DIM_GANG`, `GOMP_DIM_WORKER`, and `GOMP_DIM_VECTOR`, `clear()`, and `check()`, which tallies per-lane usage counts from encoded integers in `ary`. The file defines multiple kernels such as `gang_vector_1`, `worker_vector_2a`, and `gang_worker_vector_star_2b`, each using different `tile(...)` forms.

## Control Flow
`main` first checks whether execution is actually on an accelerator with `acc_on_device`, then runs nine specialized kernel tests on a large local array. Each test clears the array, launches a parallel region with fixed dimension clauses, writes encoded lane IDs through a tiled loop nest, and returns `check()` status; `main` fails on the first nonzero result.

## Dependencies
Depends on `<openacc.h>`, `<gomp-constants.h>`, OpenACC `tile` support, and backend support for `__builtin_goacc_parlevel_id`. AMD GCN is explicitly skipped because its vector width differs from the expected 32-lane model.

## Integration Points
Bridges front-end tile-clause parsing with libgomp/OpenACC execution geometry on the target. It also verifies that wildcard `tile(*, *)` and omitted parallel-level keywords still produce the expected distribution of gang/worker/vector IDs.

## Risks
This test encodes assumptions about 32 gangs, 32 workers, and 32 vectors and therefore is intentionally target-specific. Any backend that legalizes the loop differently while still being semantically correct could still fail the distribution checks.

## Test/Build Signals
The file adds `-fopenacc-dim=32` and uses run-time return codes instead of `assert`. Failures print which gang, worker, or vector usage count deviated, making it both a correctness test and a geometry diagnostic.
