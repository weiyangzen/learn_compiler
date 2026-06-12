# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/declare-mapper-14.c

## Purpose
Tests `declare mapper` for a struct containing a single pointer field under several map syntaxes: `*zarr`, `zarr[5]`, `zarr[5:1]`, and `zarr[5]` without an explicit base map. It checks that the mapper expands correctly regardless of how the element is referenced.

## Important APIs / Data Structures
The key data structure is `struct Z { int *arr; }`, and helper `baz(struct Z *zarr, int len)` declares the mapper locally. The tested OpenMP interfaces are multiple `target map(...)` forms applied to either one element or a slice of the `zarr` array.

## Control Flow
`baz` allocates backing arrays for `zarr[0]` and `zarr[5]`, then runs four target regions that increment either `zarr[0].arr` or `zarr[5].arr` through different map syntaxes. Host assertions verify that `zarr[0].arr` was incremented once and `zarr[5].arr` three times before cleanup.

## Dependencies
It depends on `<stdlib.h>` and `<assert.h>`, plus compiler/runtime support for local `declare mapper` declarations and target mapping of pointer-containing structs. No helper headers are required.

## Integration Points
This case complements the broader nested-mapper tests by focusing on map-syntax variants for the same mapper. It is especially relevant to compiler lowering that has to choose the right mapped object shape before the runtime sees it.

## Risks
Different syntactic forms for the same logical mapped object can expose inconsistencies in mapper expansion or base-object deduction. Since the mapper is declared inside `baz`, scope handling is another potential failure point.

## Test / Build Signals
The four target regions are intentionally redundant in behavior but diverse in syntax, which is the core signal. The final assertion counts make it easy to see which mapping form failed.
