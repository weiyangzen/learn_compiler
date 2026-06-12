# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/declare-mapper-10.c

## Purpose
Tests `declare mapper` usage with both a named mapper (`mapB`) and a `default` mapper for a nested struct member. It verifies that a mapper declared inside a local scope can be used to map pointed-to aggregate members during a target region.

## Important APIs / Data Structures
The file defines type `B` with pointer `arr` and size, plus `struct A` containing `arr1`, `arr2`, and fixed array `arr3`. Important OpenMP interfaces are `#pragma omp declare mapper (...)`, `map(mapper(default), tofrom: x.arr2[0:1])`, and a `target` region that updates mapped arrays.

## Control Flow
`main` allocates host storage for `var.arr1` and `var.arr2->arr`, then enters a local scope where it declares a mapper for `struct A` referencing the previously declared `default` mapper for `B`. The target region increments both arrays, and host-side assertions confirm that `arr1` and `arr2->arr` changed while `arr3` remained untouched.

## Dependencies
It depends on `<string.h>`, `<stdlib.h>`, and `<assert.h>`, plus compiler/runtime support for OpenMP `declare mapper` and target mapping. No project-local helpers are required.

## Integration Points
This file belongs to the declare-mapper family with `declare-mapper-11.c` through `declare-mapper-14.c`. It primarily tests compiler lowering of mapper selection and nested aggregate mapping, with runtime target map-back as the observable result.

## Risks
Named versus default mapper resolution is easy to implement incorrectly, especially when declarations appear in local scopes. Because the mapper targets pointer-containing structs, incorrect deep-copy expansion would show up as missing updates.

## Test / Build Signals
The comments explicitly note that only `default` is relied on even if GCC accepts more. It is a run test with post-target assertions about which arrays changed.
