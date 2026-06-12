# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/crash-1.c

## Purpose
This link-only regression test keeps a previously crashing routine-worker combination in coverage.

## Important APIs/Data Structures
Local functions: `worker_matmul`, `main`. Key OpenACC directives here are `#pragma acc routine worker`, `#pragma acc loop`, `#pragma acc parallel`.

## Control Flow
The file defines `worker_matmul` as an `acc routine worker`, calls it from inside a `parallel` region, and never performs any numerical validation because the target bug was a backend ICE during compilation, not a runtime wrong answer.

## Dependencies
This file has no normal `#include` dependencies beyond implicit compiler builtins. Dejagnu metadata in the header uses `dg-do`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The risk is a backend frame-layout or worker-call lowering regression, especially at low optimization levels where the comment notes an unexpected frame size problem in nvptx.

## Test/Build Signals
The primary build signal is that the file links successfully. No runtime result is needed beyond generating the offloaded code without an internal compiler error. This is primarily a link/build regression. The meaningful signal is successful offload compilation and linking, not a runtime numerical result.
