# Research: sources/gcc/libgomp/testsuite/libgomp.c++/cancel-test.h

## Purpose
Defines a small C++ helper type used by libgomp cancellation-oriented tests to track object lifetime and mutation across OpenMP regions. It helps detect leaks or missed destructors when tasks are cancelled or abandoned.

## Important APIs / Data Structures
The key data structure is `struct S` with static counter `s`, value field `v`, constructors, copy constructor, destructor, `verify()`, and `bump()`. Each constructor and the destructor updates the static count under `#pragma omp atomic`.

## Control Flow
Every construction path increments `S::s`, every destruction path decrements it, and `verify()` aborts if the net count is nonzero. Tests include this header to create objects around task and cancellation boundaries, then call `verify()` to ensure the runtime honored C++ object lifetime rules.

## Dependencies
It depends on `<stdlib.h>` for `abort`, `<omp.h>` for OpenMP support, and a compiler/runtime capable of lowering `#pragma omp atomic` inside C++ special member functions. No other project-local headers are required.

## Integration Points
This header is meant to be included by C++ tests rather than compiled on its own. It complements task and cancellation runtime paths in `task.c` by turning lost copy/destroy events into deterministic test failures.

## Risks
Because the helper uses a process-global static counter, misuse across unrelated tests would create false positives. It also only proves balance, not ordering, so some subtle lifetime bugs could still pass if they preserve the final count.

## Test / Build Signals
The repeated `#pragma omp atomic` annotations are the main signal: any test that includes this header is checking both C++ lifetime semantics and atomic lowering. There are no standalone `dg-*` directives because it is a support header.
