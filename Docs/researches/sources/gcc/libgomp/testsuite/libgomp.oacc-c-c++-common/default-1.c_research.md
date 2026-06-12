# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/default-1.c

## Purpose
This diagnostic-heavy regression test checks the default data behavior difference between `parallel` and `kernels` regions.

## Important APIs/Data Structures
Local functions: `test_parallel`, `test_kernels`, `main`. Key OpenACC directives here are `#pragma acc parallel num_gangs (32) copy (ok) copy(ondev) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop gang(static:1) /* { dg-line l_loop_i[incr c_loop_i] } */`, `#pragma acc kernels copy(ondev) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop /* { dg-line l_loop_i[incr c_loop_i] } */`. Runtime/library entry points referenced directly include `acc_on_device`, `acc_device_not_host`. Direct includes in this file are `#include <openacc.h>`.

## Control Flow
`test_parallel` relies on the default `firstprivate` treatment of the scalar `val` and default copy behavior for the array `ary`, while `test_kernels` relies on `kernels` treating `val` as copyable state that persists across the sequentialized loop. `main` runs both helpers and returns failure if either semantic contract changes.

## Dependencies
Compile-time dependencies are the listed headers `<openacc.h>`. Dejagnu metadata in the header uses `dg-additional-options`, `dg-prune-output`, `dg-line`, `dg-message`, `dg-note`, `dg-optimized`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The file deliberately compares or mixes `kernels` and `parallel` execution paths, so it integrates multiple OpenACC lowering pipelines in one test.

## Risks
The risk is silent default-clause drift during front-end or kernels-decomposition changes. Because the file also expects optimizer notes, it can catch both semantic and analysis-pipeline regressions.

## Test/Build Signals
Success means both helpers return zero and the requested decomposition/privatization diagnostics remain emitted. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
