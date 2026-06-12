# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/insufficient-resources.c

## Purpose
This negative runtime test intentionally asks for an invalid execution shape on NVIDIA by setting `GOMP_OPENACC_DIM` and then launching nested worker/vector loops.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc parallel vector_length (32)`, `#pragma acc loop worker`, `#pragma acc loop vector`. Direct includes in this file are `#include <stdlib.h>`, `#include <stdio.h>`.

## Control Flow
The program itself is minimal: it enters one `parallel vector_length(32)` region, nests `worker` and `vector` loops, and does no useful work.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`, `<stdio.h>`. Dejagnu metadata in the header uses `dg-set-target-env-var`, `dg-shouldfail`, `dg-output`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The point is to validate runtime resource checking rather than computation. If the runtime accepts an impossible worker count, later kernels may fail unpredictably instead of reporting the resource issue cleanly.

## Test/Build Signals
The expected signal on NVIDIA is failure with the diagnostic `The Nvidia accelerator has insufficient resources`. This is expected to fail in a controlled way; the meaningful signal is the stated diagnostic or output rather than normal completion.
