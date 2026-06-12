# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c/print-1.c

## Purpose
Smoke test proving that `printf` from inside an OpenACC parallel region produces observable device-side output.

## Important APIs/Data Structures
Uses a single global `int var = 42` and a `#pragma acc parallel` region that calls `printf("The answer is %d\n", var)`.

## Control Flow
`main` launches one parallel region containing the print call and then returns. There is no host-side verification logic; output matching is delegated to the testsuite harness.

## Dependencies
Depends on device-side `printf` support in the selected OpenACC offload environment and `<stdio.h>`. It assumes the backend routes device output back to the host stream.

## Integration Points
Exercises runtime support for device I/O and parameter marshalling of scalar globals into a formatted print call. This is often a separate support path from ordinary arithmetic kernels.

## Risks
Output timing and line ending conventions vary across targets, so the harness uses a tolerant regex. The test does not prove parallel-print ordering or buffering behavior beyond one simple line.

## Test/Build Signals
The decisive signal is `dg-output "The answer is 42(...)"`. A normal run that emits the expected line passes.
