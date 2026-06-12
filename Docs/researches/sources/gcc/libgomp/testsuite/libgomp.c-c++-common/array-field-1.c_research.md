# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/array-field-1.c

## Purpose
Verifies target mapping of an array field embedded within a heap-allocated struct. The test ensures that explicit section mapping like `myz->arr[0:N]` and a sibling scalar field map back correctly after target execution.

## Important APIs / Data Structures
The key data structure is `struct Z` with pointer field `ptr`, fixed array `arr[N]`, and scalar `c`. The OpenMP surface under test is `#pragma omp target map(tofrom:myz->arr[0:N], myz->c)`.

## Control Flow
`main` allocates and zero-initializes one `struct Z`, enters a target region that increments every element in `arr` and the scalar `c`, then validates on the host that all mapped values were written back. The pointer member is intentionally unused, keeping the mapping focused on direct fields.

## Dependencies
The file depends on `<stdlib.h>`, `<string.h>`, and `<assert.h>`, plus target-offload or fallback host execution support for `#pragma omp target`. No helper headers are required.

## Integration Points
This case is part of the mapping-semantic family with `array-of-struct-*` and `baseptrs-*`, but it isolates the simpler field-section form. It exercises compiler mapping analysis more than allocator runtime logic.

## Risks
Field-based mapping bugs often depend on layout and offset calculations, especially when only a subobject is named. Because the test does not use `ptr`, it would not catch interactions between pointer members and sibling array fields.

## Test / Build Signals
The `dg-do run` directive and the explicit `target map(tofrom: ...)` clause are the primary signals. Successful post-target assertions confirm host/device map-back behavior for struct fields.
