# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/data-clauses-parallel-ipa-pta.c

## Purpose
This wrapper reruns the `parallel` data-clause matrix under link-time optimization with `-fipa-pta` enabled.

## Important APIs/Data Structures
Direct includes in this file are `#include "data-clauses-parallel.c"`.

## Control Flow
Its control flow is just an `#include` of the corresponding non-LTO wrapper, so the real executable body comes from the listed shared files rather than this stub.

## Dependencies
Compile-time dependencies are the listed headers `"data-clauses-parallel.c"`. The wrappers depend directly on the listed shared header `data-clauses.h` for the executable body. Dejagnu metadata in the header uses `dg-do`, `dg-additional-options`, `dg-prune-output`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
Its integration point is the standard libgomp OpenACC compile-and-run pipeline: front end parsing, offload lowering, runtime launch, and result copy-back.

## Risks
The risk is optimizer-induced alias reasoning changing mapping or scalar copy semantics during LTO partitioning. These wrappers exist because the code can be correct in normal compilation and still regress when IPA-PTA rewrites it.

## Test/Build Signals
The build signals are the additional `-flto -flto-partition=max -fipa-pta` options and the expected absence of runtime aborts. The `dg-prune-output` line also documents that serial-compilation warnings are not considered failures. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
