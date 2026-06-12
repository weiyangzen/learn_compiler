# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/atomic-20.c

## Purpose
Mirrors `atomic-19.c` for floating-point operands. It verifies that OpenMP compare-style atomics handle `float` values and mixed floating/integer literals correctly across the same family of directive forms.

## Important APIs / Data Structures
The file uses global `float x` and local variables `v` and `r` while exercising `#pragma omp atomic compare`, `capture`, `update`, and modifier combinations. There are no custom data structures.

## Control Flow
`main` performs a sequence of compare-style atomic operations on `x`, reading it back after each step and aborting on mismatch. The cases intentionally mix `float`, `double`, and `long double` literals in the source expressions to stress type conversion during lowering.

## Dependencies
It depends on compiler/runtime support for OpenMP atomic compare constructs and on the externally declared `abort` symbol. No additional headers or helper files are needed.

## Integration Points
This file is the floating-point companion to `atomic-19.c` and pairs with `atomic-21.c`, which pushes representation-sensitive equality further. It is mainly a semantics and code-generation regression test rather than a concurrency stress test.

## Risks
Floating-point comparison and conversion rules make this more delicate than the integer case, especially when literals of different types appear in the same expression. Because the test uses exact values like 6, 8, and 12, it avoids rounding noise but still exposes lowering bugs.

## Test / Build Signals
The repeated use of compare-style atomic forms with floating literals is the main signal. The file is a direct run test with host-side aborts after each step.
