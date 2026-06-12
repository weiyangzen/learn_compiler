# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/declare-mapper-11.c

## Purpose
Checks that a typedef-tagged struct (`B_tag`) works correctly with `declare mapper` and with a mapper for a containing struct. It is a simpler mapper test that avoids named/default mapper selection complexity.

## Important APIs / Data Structures
The file defines typedef `B` over `struct B_tag`, containing pointer `arr` and size, and `struct A` containing `arr1`, `arr2`, and `arr3`. Important directives are a global `#pragma omp declare mapper (B myb)` and a local `declare mapper` for `struct A`.

## Control Flow
`main` allocates arrays for `arr1` and `arr2->arr`, then in a nested scope declares a mapper for `struct A` that maps `x.arr2[0:1]`. A target region increments `var.arr1[i]` and `var.arr2->arr[i]`, after which host assertions verify the expected updates and that `arr3` stayed zero.

## Dependencies
It depends on `<string.h>`, `<stdlib.h>`, and `<assert.h>`, plus OpenMP mapper and target support. No project-local helper headers are involved.

## Integration Points
This file complements `declare-mapper-10.c` by stripping the named/default distinction and focusing on typedef/tag handling in mapper declarations. It remains primarily a compiler-lowering test with runtime validation.

## Risks
Typedef and tag resolution can be a source of mapper lookup bugs, especially when nested within another mapper declaration. Deep-copy semantics for `arr2->arr` must also remain correct.

## Test / Build Signals
The single global mapper declaration plus local containing-struct mapper make the intent compact and clear. The file is a normal run test with host assertions.
