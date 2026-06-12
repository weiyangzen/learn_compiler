# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/firstprivate-mappings-1.c

## Purpose
This wrapper keeps the common OpenACC `firstprivate` mapping test in the C/C++ OpenACC lane while reusing the shared `c-c++-common/goacc` test body.

## Important APIs/Data Structures
Direct includes in this file are `#include "../../../gcc/testsuite/c-c++-common/goacc/firstprivate-mappings-1.c"`.

## Control Flow
Locally it only carries front-end options and includes the shared source. All semantic control flow lives in the included file rather than here.

## Dependencies
Compile-time dependencies are the listed headers `"../../../gcc/testsuite/c-c++-common/goacc/firstprivate-mappings-1.c"`. Its behavior likewise depends on the included shared GCC testsuite source `../../../gcc/testsuite/c-c++-common/goacc/firstprivate-mappings-1.c`, which is outside this assignment's allowed source set. Dejagnu metadata in the header uses `dg-additional-options`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
Its integration point is the standard libgomp OpenACC compile-and-run pipeline: front end parsing, offload lowering, runtime launch, and result copy-back.

## Risks
The main integration risk is that this OpenACC-specific wrapper stops compiling or applying the intended ABI-warning suppression to the shared test body.

## Test/Build Signals
Build success means the included test body compiles under this wrapper. Runtime success is delegated to that shared test body. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
