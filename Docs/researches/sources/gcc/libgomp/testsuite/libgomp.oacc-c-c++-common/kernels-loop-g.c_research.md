# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-loop-g.c

## Purpose
These tests validate the common case of loops executed inside `kernels` regions, with variants for explicit dimensions, odd trip counts, nested loops, external data regions, and pre-existing device mappings.

## Important APIs/Data Structures
Direct includes in this file are `#include "kernels-loop.c"`.

## Control Flow
Most variants allocate arrays, populate one or two inputs on the host or device, run one or more `kernels` regions that fill or combine arrays, and then compare the result against a simple arithmetic reference. `kernels-loop-2.c` adds explicit `num_gangs`, `num_workers`, and `vector_length` settings; `kernels-loop-n.c` varies the trip count through a helper argument; `kernels-loop-nest.c` uses a 2-D matrix; and the `data*` variants split mapping lifetime across `data`, `enter data`, `exit data`, or `update device`.

## Dependencies
Compile-time dependencies are the listed headers `"kernels-loop.c"`. This file depends on the listed sibling `kernels-loop.c` through textual inclusion, adding only debug-related compile options. Dejagnu metadata in the header uses `dg-additional-options`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
Its integration point is the standard libgomp OpenACC compile-and-run pipeline: front end parsing, offload lowering, runtime launch, and result copy-back.

## Risks
The common risks are wrong loop analysis for large or non-divisible trip counts, incorrect reuse of present mappings across multiple kernels, and failure to respect runtime-supplied dimension clauses. `kernels-loop-g.c` specifically adds debug-info coverage on top of the shared `kernels-loop.c` body.

## Test/Build Signals
These are run tests. Success means the arithmetic identity `c[i] == a[i] + b[i]` or the file-specific fill pattern holds for every element after the relevant copyout. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
