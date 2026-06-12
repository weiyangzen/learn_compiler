# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-alias-ipa-pta-2.c

## Purpose
These small run tests verify that `kernels` regions combined with `pcopyout` behave correctly under IPA points-to analysis, both when objects are distinct and when pointers alias.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc kernels pcopyout (a[0:N], b[0:N], c[0:N])`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
Each file allocates or declares three arrays, writes a few values inside one `kernels` region, and then checks the host result after the region. The `-2` and `-3` variants differ only in aliasing: one uses separate allocations, the other makes `b` alias `a`.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`. Dejagnu metadata in the header uses `dg-additional-options`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the `kernels` analysis/decomposition path rather than only the explicit `parallel loop` path.

## Risks
The risk is optimizer reasoning rewriting device copies or stores under the assumption that pointers cannot alias, especially with `-fipa-pta` enabled.

## Test/Build Signals
Success means the host-observed values match the aliasing pattern encoded by the source, proving that offloaded stores respected real alias relationships. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
