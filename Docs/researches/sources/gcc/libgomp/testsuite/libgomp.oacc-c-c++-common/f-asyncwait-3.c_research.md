# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/f-asyncwait-3.c

## Purpose
These files validate OpenACC `async` and `wait` semantics for both `parallel` and `kernels` constructs, with extra optimizer-note coverage for kernels decomposition.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc parallel copy (a[0:N]) async (0) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop /* { dg-line l_loop_i[incr c_loop_i] } */`, `#pragma acc parallel copy (b[0:N]) async (1) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc wait (0, 1)`, `#pragma acc parallel copy (a[0:N], b[0:N], c[0:N]) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc kernels copy (a[0:N]) async (0)`, and 2 more. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
This variant separates the wait from the later compute construct: it launches queues `0` and `1`, executes an explicit `wait (0, 1)`, and only then launches the dependent kernel. It again mirrors the pattern for both `parallel` and `kernels`.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`. Dejagnu metadata in the header uses `dg-do`, `dg-additional-options`, `dg-prune-output`, `dg-line`, `dg-message`, `dg-note`, `dg-optimized`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags. The runtime queue model is a functional dependency: async queue IDs and waits must be honored consistently across compute and data directives.

## Integration Points
The file deliberately compares or mixes `kernels` and `parallel` execution paths, so it integrates multiple OpenACC lowering pipelines in one test.

## Risks
These tests are sensitive to queue dependency edges, especially when waits are attached to a compute construct versus issued as separate directives. The kernels variants also guard the interaction between async scheduling and the decomposition pipeline.

## Test/Build Signals
A successful run keeps every arithmetic postcondition correct, with the final dependent values proving that waits really synchronized the prior async launches. The expected optimizer notes named in the source are also part of the intended signal. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
