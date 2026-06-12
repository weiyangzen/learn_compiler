# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vprop-2.c

## Purpose
Validates loop-variable handling and value propagation when the outer gang loop uses small integral types, including edge values for signed and unsigned `char` and `short`.

## Important APIs/Data Structures
A macro `test(idx,type,ngangs)` generates four test functions over different integer types and large `num_gangs` values. Each test fills an integer array `b[100]` inside an OpenACC parallel region with nested `gang` and `vector` loops.

## Control Flow
Each generated test zeroes `b`, launches a `num_gangs(ngangs)` region, iterates `j` from `0` to `4` in the requested type, fills twenty entries per `j` with `-2`, then asserts all one hundred slots were written correctly. `main` runs the four generated tests.

## Dependencies
Depends on OpenACC `num_gangs`, `gang`, and `vector` semantics, plus correct induction-variable widening/lowering for small integer types. Uses `<assert.h>` only.

## Integration Points
Protects codegen around induction variable types and launch-geometry metadata at the same time. The huge `num_gangs` constants stress that loop-variable type choice should not corrupt iteration semantics.

## Risks
The test checks final values, not actual gang counts, so some launch-geometry bugs could still slip through if the loop is serialized. It also assumes `-2` fits and round-trips consistently through the generated code path.

## Test/Build Signals
`dg-do run` with `assert`-based verification. Coverage comes from the four generated type-specialized functions and their shared kernel pattern.
