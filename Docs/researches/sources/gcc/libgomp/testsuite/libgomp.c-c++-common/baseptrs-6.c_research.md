# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/baseptrs-6.c

## Purpose
Tests OpenMP target data management for an array of pointers using `target enter data`, `target exit data`, `target data`, and direct `target` regions. It verifies that partially mapped pointees remain associated correctly across multiple regions.

## Important APIs / Data Structures
The main data structure is `int *a[N]`, each pointing to an `M`-element heap buffer. The tested directive surface includes `target enter data map(alloc: a[0:N])`, per-element `map(to: a[i][0:M])`, `target exit data map(release: ...)`, nested `target data`, and `target map(tofrom: a[7][0:M])`.

## Control Flow
`main` allocates all rows, enters device data for the pointer array and each pointee, fills all elements in a target region, then explicitly copies each row back and releases mappings. It then performs two additional scoped target-data tests that increment only row 5 and row 7, finally asserting that every element equals `i + j` plus the row-specific increments.

## Dependencies
It depends on `<stdlib.h>` and `<assert.h>`, plus target-data support in the OpenMP runtime/compiler. No project-local helpers are involved.

## Integration Points
This file extends the base-pointer family from pure `target map(...)` to persistent data regions and explicit enter/exit operations. It complements `baseptrs-7.c`, which tests section-based mapping of a double-pointer graph.

## Risks
Persistent association between the host pointer array and individual pointees is easy to break if the runtime mishandles enter/exit ordering. The mix of `alloc`, `to`, `from`, and `release` clauses also creates several chances for reference-count mismatches.

## Test / Build Signals
The `dg-do run` directive and the layered enter/exit/data usage are the main signals. Final host assertions across every row provide broad coverage of association and copy-back behavior.
