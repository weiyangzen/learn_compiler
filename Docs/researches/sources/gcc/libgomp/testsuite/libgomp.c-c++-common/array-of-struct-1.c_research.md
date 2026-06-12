# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/array-of-struct-1.c

## Purpose
Tests OpenMP target mapping over an array of structs where the fixed array field appears before the pointer field. It checks that both direct array members and pointed-to dynamic arrays can be mapped from selected struct elements.

## Important APIs / Data Structures
The file defines `struct Z` with layout `arr`, `ptr`, `c`, and helper `foo(struct Z *zarr, int len)`. The OpenMP surface includes several `target` regions with different map forms: `zarr`, `zarr[5].ptr`, `zarr[4].arr[0:len]`, and `zarr[2].arr[0:len]`.

## Control Flow
`main` zeroes an array of ten structs and allocates `ptr` storage for each element, then calls `foo`. `foo` runs four target regions, each incrementing one mapped subobject from a different struct element, after which `main` asserts that only the intended arrays were updated.

## Dependencies
It depends on `<stdlib.h>`, `<string.h>`, and `<assert.h>`, plus OpenMP target mapping support. No project-local helpers are used.

## Integration Points
This file is paired with `array-of-struct-2.c`; the only intended difference is member order. Together they check that mapping logic follows actual layout and base-pointer rules rather than assuming a particular field arrangement.

## Risks
Member-order sensitivity is the main risk area, especially for compilers or runtimes that derive map descriptors incorrectly from nested designators. The test also assumes the target runtime can reconstruct pointed-to storage mappings from the explicit `ptr` clauses.

## Test / Build Signals
The leading comment explicitly says it mirrors `array-of-struct-2.c` except for field order, which is itself a strong signal about the bug class under test. It is a plain run test with host-side assertions.
