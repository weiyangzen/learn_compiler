# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/declare-mapper-13.c

## Purpose
Checks that an identity mapper for a simple struct behaves like the default mapper. It compares implicit mapping behavior with and without an explicit `map(x)` clause after declaring `#pragma omp declare mapper (struct T v) map(v)`.

## Important APIs / Data Structures
The main data structure is `struct T { int a; int b; int c; }`. The important functions are `foo` and `bar`, and the key directives are a plain `target`, a `declare mapper` identity declaration, and `target map(x)`.

## Control Flow
`foo` initializes a local `struct T`, enters a target region that increments selected fields without an explicit mapper, and asserts the expected updates. `bar` repeats the exercise after the identity mapper declaration, first with an implicit target region and then with `target map(x)`, verifying that behavior remains the same.

## Dependencies
It depends on `<assert.h>` and on compiler/runtime support for `declare mapper` and target mapping. No helper headers or runtime APIs beyond target support are used.

## Integration Points
This file is a semantic baseline for the mapper family: it proves that an identity mapper should not change behavior relative to default mapping. It is primarily a compiler and mapping semantics test.

## Risks
Identity mappers seem simple but can still perturb mapping rules if the compiler gives them special treatment. Because the struct has only scalar fields, this test will not catch deep-copy issues that appear in the other mapper cases.

## Test / Build Signals
The inline comment explicitly states the intended equivalence with the default mapper. The file is a run test with compact assertions comparing implicit and explicit mapping behavior.
