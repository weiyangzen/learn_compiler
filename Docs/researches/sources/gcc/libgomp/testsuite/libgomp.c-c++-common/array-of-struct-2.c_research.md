# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/array-of-struct-2.c

## Purpose
Checks the same target-mapping scenarios as `array-of-struct-1.c`, but with the pointer field placed before the fixed array field in the struct layout. The goal is to detect layout-sensitive mapping bugs.

## Important APIs / Data Structures
The key pieces are `struct Z` with layout `ptr`, `arr`, `c` and helper `foo(struct Z *zarr, int len)`. The file uses the same variety of `target map(...)` clauses as `array-of-struct-1.c` across direct array members and pointed-to dynamic storage.

## Control Flow
`main` initializes an array of structs and allocates backing storage for every `ptr`, then invokes `foo`. `foo` executes four target regions that increment different mapped members, and `main` validates that the expected arrays in elements 2, 3, 4, and 5 changed exactly once.

## Dependencies
It depends on `<stdlib.h>`, `<string.h>`, and `<assert.h>`, plus OpenMP target mapping support. No additional project-local headers are needed.

## Integration Points
This file should be read together with `array-of-struct-1.c`; the pair forms a regression check against struct-layout-dependent map lowering or runtime descriptor generation. It also sits near the `array-field-1.c` and `baseptrs-*` mapping tests in scope.

## Risks
Any implementation that accidentally assumes a specific member order could pass one file and fail the other. Because the test only observes final values, it will not pinpoint whether the failure arose in compiler lowering or runtime map-table handling.

## Test / Build Signals
The top comment documents the intentional one-variable difference from `array-of-struct-1.c`. The test is a standard run case with post-target assertions.
