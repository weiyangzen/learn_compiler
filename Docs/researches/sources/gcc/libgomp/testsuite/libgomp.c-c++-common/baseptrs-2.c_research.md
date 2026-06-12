# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/baseptrs-2.c

## Purpose
Checks target mapping for multiple related base pointers that alias through nested structs and sibling members. It exercises both pointed-to dynamic arrays and direct fixed arrays inside mapped structs.

## Important APIs / Data Structures
The file defines structs `sc`, `sb`, and `sa`, where `sa` contains both `sb *b` and `sc *c`, and `sb` in turn points to another `sc`. The OpenMP surface includes two `target` regions with explicit map clauses for `p->b`, `p->b->c`, `p->c`, and their `ptr`/`arr` members.

## Control Flow
`main` allocates the object graph, zero-initializes all arrays, runs one target region that updates the dynamically allocated `ptr` arrays, then a second region that updates the embedded fixed arrays. Final host-side assertions check all four update patterns independently.

## Dependencies
The file depends on `<stdlib.h>`, `<string.h>`, and `<assert.h>`, plus OpenMP target support. No helper headers are used.

## Integration Points
This is another targeted base-pointer mapping regression alongside `baseptrs-1.c`, but with more aliasing between mapped objects. It focuses on compiler/runtime map-table correctness rather than allocator or task behavior.

## Risks
Aliasing between `p->b->c` and `p->c`-related clauses can expose ordering or descriptor bugs in mapping logic. Because the test uses both dynamic and fixed arrays, failures may stem from either pointer mapping or direct-member mapping.

## Test / Build Signals
The two separate target regions and four postconditions provide clear signals for which mapping flavor failed. It is a straightforward run test with host assertions.
