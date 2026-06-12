# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-64-1.c

## Purpose
Checks that the NVIDIA backend warns when an impossible `num_workers(16)` is requested together with `vector_length(64)`, and that it ignores the invalid worker count.

## Important APIs/Data Structures
Contains a minimal `#pragma acc parallel vector_length(64) num_workers(16)` region with nested `worker` and `vector` loops that do no work. The important contract is the expected `dg-warning`.

## Control Flow
`main` simply launches the region and returns. There is no data validation because the point is compile/run acceptance with a warning rather than computation.

## Dependencies
Depends on NVIDIA-specific OpenACC resource validation. The warning text references backend knowledge that only 15 workers are usable in this geometry.

## Integration Points
Exercises constraint checking between requested OpenACC launch dimensions and the hardware/plugin limits used during kernel setup.

## Risks
The exact warning text is part of the test contract. If resource accounting changes or diagnostics are reworded, the test may fail even if the runtime behavior remains acceptable.

## Test/Build Signals
The key signal is the `dg-warning` about using `num_workers(15)` and ignoring `16` on NVIDIA. Normal execution after that warning is considered success.
