# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/allocate-3.c

## Purpose
Extends `allocate-1.c` by combining explicit allocator selection with explicit `align(...)` modifiers on many directive forms. It verifies that both allocator and alignment clauses are honored simultaneously.

## Important APIs / Data Structures
Like `allocate-1.c`, the file defines `struct S`, helper `foo`, and uses `omp_allocator_handle_t` plus allocator setup APIs. The tested constructs include `allocate (align (...) : ...)`, `allocate (allocator (h), align (...) : ...)`, and combinations of those clauses across `parallel`, `teams`, loops, tasks, reductions, and `scope`.

## Control Flow
`main` creates a custom allocator and calls `foo`, which runs a long series of OpenMP regions. Each region checks both semantic correctness of privatized or reduced values and address alignment against the exact clause-specified boundary, ranging from 8 to 128 bytes depending on the object.

## Dependencies
It depends on `<omp.h>`, `<stdlib.h>`, and `<stdint.h>`, and on compiler/runtime support for the richer `allocate` clause syntax introduced in newer OpenMP versions. No project-local helpers are used.

## Integration Points
This is the highest-coverage directive-allocation test in the subset, marrying compiler clause lowering to allocator runtime behavior. It complements `allocate-1.c`, which tests similar constructs without explicit `align(...)` on every case.

## Risks
The combination of many directive forms and several alignment values creates a large surface for subtle lowering bugs. As with `allocate-1.c`, some implementation latitude around privatized storage means only selected objects are checked for alignment.

## Test / Build Signals
The heavy use of `allocate` clauses with both `allocator` and `align` modifiers is the central signal. The file is a runtime integration test with direct aborts rather than dump scans.
