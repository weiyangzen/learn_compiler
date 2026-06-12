# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/data-firstprivate-1.c

## Purpose
This regression test explores how `firstprivate` is initialized when a compute construct is lexically nested inside a `data` region versus merely dynamically nested through a helper call.

## Important APIs/Data Structures
Local functions: `lexically_nested`, `dynamically_nested_compute_1`, `dynamically_nested_compute_2`, `dynamically_nested`, `main`. Key OpenACC directives here are `#pragma acc data \`, `#pragma acc parallel \`. The `ACC_MEM_SHARED` macro gates several assertions, so host-shared and discrete-device behavior are both part of the contract. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
The file splits the scenarios into `lexically_nested`, `dynamically_nested_compute_1`, `dynamically_nested_compute_2`, and `dynamically_nested`. Each path first mutates a mapped global through a `present` region, then launches a `firstprivate` region and checks whether the initial value came from the device copy or the current host value.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The comments explicitly point at current behavior versus expected behavior for PR92036, so this file is guarding a nuanced semantic boundary rather than a simple arithmetic result. Shared-memory and discrete-device targets intentionally differ.

## Test/Build Signals
Build and runtime success mean the observed value source matches the currently documented behavior in both lexical and dynamic nesting arrangements. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
