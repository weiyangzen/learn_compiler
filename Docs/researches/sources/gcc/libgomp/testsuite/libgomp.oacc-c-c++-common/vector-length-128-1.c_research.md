# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-128-1.c

## Purpose
Verifies that an explicit `vector_length(128)` clause on an OpenACC parallel region produces a 128-lane vector launch and still computes a simple elementwise sum correctly.

## Important APIs/Data Structures
Uses global arrays `a`, `b`, `c`, scalar `n`, and a `#pragma acc parallel vector_length(128)` region containing `#pragma acc loop vector`. It also relies on offload dumps and `GOMP_DEBUG` output as observable metadata.

## Control Flow
`main` initializes input arrays, launches the vectorized kernel that computes `c[i] = a[i] + b[i]`, then validates every result on the host. There are no helper routines.

## Dependencies
Restricted to `openacc_nvidia_accel_selected`, with `-foffload=-fdump-tree-oaccloops` and `GOMP_DEBUG=1`. The test assumes NVPTX launches report gangs/workers/vectors in debug output.

## Integration Points
Exercises front-end clause parsing, middle-end OpenACC loop metadata generation, and NVIDIA launch-geometry selection in the runtime/plugin layer.

## Risks
It is target-specific and partly tied to debug text formatting. A backend that computes correctly but changes dump formatting or debug phrasing can still fail the harness.

## Test/Build Signals
Pass criteria combine run-time correctness, a tree-dump regex matching `oacc function (1, 1, 128)`, and expected `GOMP_DEBUG` launch output showing `vectors=128`.
