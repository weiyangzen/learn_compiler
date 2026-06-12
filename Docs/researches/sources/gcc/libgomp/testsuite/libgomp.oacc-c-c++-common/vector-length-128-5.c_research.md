# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-128-5.c

## Purpose
Verifies that the compiler option `-fopenacc-dim=:2:128` establishes worker and vector defaults for a kernel that does not spell them out in source.

## Important APIs/Data Structures
The kernel uses plain `#pragma acc parallel`, then nested `worker` and `vector` loops over the standard arrays `a`, `b`, and `c`. Geometry is observed through the offload dump and `GOMP_DEBUG` output.

## Control Flow
`main` initializes inputs, runs the nested loop kernel, and checks the final sums. The explicit distinction from the source-clause variant is that all geometry comes from the command-line default.

## Dependencies
Requires NVIDIA offloading, `-fopenacc-dim=:2:128`, and the offload dump. It depends on compiler propagation of default worker/vector dimensions into kernel metadata.

## Integration Points
Protects the build-option pathway that feeds OpenACC launch defaults into the generated outlined kernel and later into libgomp's launch request.

## Risks
As with the related geometry tests, formatting of debug text and dump metadata is part of the contract. It also leaves gang count at its default, so it does not cover full three-dimensional configuration.

## Test/Build Signals
Expected signals are correct arithmetic, a dump entry matching `oacc function (1, 2, 128)`, and debug output showing one gang, two workers, and 128 vectors.
