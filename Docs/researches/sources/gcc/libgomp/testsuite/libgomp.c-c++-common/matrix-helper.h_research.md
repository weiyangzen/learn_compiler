# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-helper.h

## Purpose
This header provides reusable definitions for matrix multiplication kernels instantiated under different OpenMP directives and transformations. It is not a standalone dg test; instead it centralizes macros, helper routines, or loop templates that listed companion files include to instantiate multiple related cases. In this subset, the header exposes print_matrix, CAT, XCAT, DO_PRAGMA, XDO_PRAGMA so the surrounding tests can vary directives without duplicating the core kernel.

## Important APIs/Data Structures
Defined entry points include `print_matrix`. Preprocessor hooks that shape the generated test include `CAT`, `XCAT`, `DO_PRAGMA`, and `XDO_PRAGMA`. Support code relies on `fprintf`.

## Control Flow
When this header is included, it emits helper code rather than executing immediately. The generated control flow revolves around print_matrix and macro-controlled OpenMP directives such as none. That structure lets companion translation units reuse the same loop body or verification logic while swapping schedules, transforms, or offload wrappers.

## Dependencies
Direct includes are `<stdio.h>` and `<stdlib.h>`. Within the listed subset it is consumed by `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-transform-variants-1.h`.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are reuse by listed companions `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-transform-variants-1.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
The matrix kernels are strong semantic smoke tests for transformation passes: wrong tiling, unrolling, mapping, or worksharing should show up as numeric mismatches.

## Test/Build Signals
The primary signal is printed diagnostics followed by explicit failure paths. File-local evidence comes from printed diagnostics followed by explicit failure paths, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
