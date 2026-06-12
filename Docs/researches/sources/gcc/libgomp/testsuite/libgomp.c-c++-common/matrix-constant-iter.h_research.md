# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-constant-iter.h

## Purpose
This header provides reusable definitions for matrix multiplication kernels instantiated under different OpenMP directives and transformations. It is not a standalone dg test; instead it centralizes macros, helper routines, or loop templates that listed companion files include to instantiate multiple related cases. In this subset, the header exposes MULT, MAIN, FUN_NAME_SUFFIX, MULT, MAIN so the surrounding tests can vary directives without duplicating the core kernel.

## Important APIs/Data Structures
Defined entry points include `MULT` and `MAIN`. Preprocessor hooks that shape the generated test include `FUN_NAME_SUFFIX`, `MULT`, and `MAIN`. Support code relies on `abort`, `free`, `malloc`, `memset`, and `printf`.

## Control Flow
When this header is included, it emits helper code rather than executing immediately. The generated control flow revolves around MULT, MAIN and macro-controlled OpenMP directives such as none. That structure lets companion translation units reuse the same loop body or verification logic while swapping schedules, transforms, or offload wrappers.

## Dependencies
Direct includes are `<stdlib.h>`, `<string.h>`, `<stdio.h>`, and `<math.h>`.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are the standard GCC/libgomp testsuite compile-and-run harness. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
The matrix kernels are strong semantic smoke tests for transformation passes: wrong tiling, unrolling, mapping, or worksharing should show up as numeric mismatches.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
