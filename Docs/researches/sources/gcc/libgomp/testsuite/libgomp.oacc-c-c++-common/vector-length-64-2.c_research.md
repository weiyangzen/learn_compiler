# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-64-2.c

## Purpose
Negative test ensuring that a runtime-provided worker count via `GOMP_OPENACC_DIM=:16:` can make a `vector_length(64)` kernel fail on NVIDIA due to insufficient barrier resources.

## Important APIs/Data Structures
Uses a no-op `#pragma acc parallel vector_length(64)` region with nested worker/vector loops. The behavior is driven by the `GOMP_OPENACC_DIM` environment variable rather than source clauses.

## Control Flow
`main` launches the kernel and returns if no failure occurs, but the harness expects execution to fail and print a specific message about insufficient barrier resources.

## Dependencies
Depends on NVIDIA offloading and runtime interpretation of `GOMP_OPENACC_DIM`. It also depends on the backend surfacing barrier-resource exhaustion as a user-visible failure.

## Integration Points
Tests the runtime environment-override path rather than compiler diagnostics. It complements the compile-time warning test by covering launch-time failure instead of source-level rejection.

## Risks
This is highly backend-specific and tied to a particular failure mode and message string. If the plugin changes how it reports launch-resource exhaustion, the test will need maintenance.

## Test/Build Signals
The harness sets `GOMP_OPENACC_DIM=:16:`, marks the test `dg-shouldfail` on NVIDIA, and expects output containing `insufficient barrier resources`.
