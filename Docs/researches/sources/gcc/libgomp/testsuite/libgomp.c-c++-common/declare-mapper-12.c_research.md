# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/declare-mapper-12.c

## Purpose
Exercises multiple mapper namespaces and types in separate scopes, including repeated use of a mapper name (`samename`) on different types. It verifies that local mapper declarations resolve by type and scope as expected.

## Important APIs / Data Structures
The file defines pointer-carrying structs `B`, `C`, and containing `struct A` with `arr1`, `arr2`, and `arr3`. OpenMP interfaces under test include `declare mapper (samename : B ...)`, `declare mapper (default : B ...)`, later analogous declarations for `C`, and local mappers for `struct A` that explicitly select `mapper(default)`.

## Control Flow
`main` allocates storage for both `B` and `C`-based members, then enters one scoped target test that increments `arr1` and `arr2->arr`, followed by a second scoped target test that increments `arr1` and `arr3->arr` using newly declared mappers for `C`. Final assertions confirm that `arr1` was updated twice while the two pointed-to arrays were updated once each.

## Dependencies
It depends on `<string.h>`, `<stdlib.h>`, and `<assert.h>`, plus compiler/runtime support for scoped `declare mapper` declarations and target mapping. No auxiliary project-local headers are needed.

## Integration Points
This is one of the richer mapper name-resolution tests in the subset, complementing `declare-mapper-10.c` and `declare-mapper-11.c`. It is useful for validating symbol-table and scope handling in the front end while still requiring correct runtime mapping.

## Risks
Reusing mapper names across types and scopes is a common source of lookup bugs. Because the file relies on local-scope declarations, implementations that flatten or mis-handle mapper scope could update the wrong member or fail to map deeply enough.

## Test / Build Signals
The two scoped mapper blocks are the central signal. The run-test assertions distinguish clearly between the first and second mapper application paths.
