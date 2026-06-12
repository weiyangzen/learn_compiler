# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/variable-not-offloaded.c

## Purpose
Compile/link-time diagnostic test ensuring a global variable used inside an OpenACC routine is rejected unless it is covered by an appropriate `declare` directive.

## Important APIs/Data Structures
Defines a global `int var` and a `#pragma acc routine` function `foo()` that increments it. `main` invokes `foo()` from within a `#pragma acc parallel` region.

## Control Flow
There is no meaningful run-time path because the expected outcome is a front-end error attached to `var`. The routine and parallel region exist only to force offload analysis of the variable reference.

## Dependencies
Depends on the OpenACC semantic checker and the compiler's handling of globals captured by device routines. No external runtime behavior is needed because the file is a `dg-do link` diagnostic test.

## Integration Points
Targets the boundary between routine lowering and data environment analysis. It ensures the compiler enforces explicit variable offloading requirements rather than silently materializing a host-only symbol on the device.

## Risks
Diagnostic wording is part of the test contract, so internal message changes can fail the test even when semantics remain correct. The file only checks the missing-declare case, not valid alternatives.

## Test/Build Signals
The decisive signal is the `dg-error` on `var` complaining that a `declare` directive is required. The test is successful when compilation reports that error and the harness treats it as expected.
