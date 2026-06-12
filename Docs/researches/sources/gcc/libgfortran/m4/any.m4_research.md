# Research: sources/gcc/libgfortran/m4/any.m4

## Purpose
`any.m4` generates implementations of the `ANY` intrinsic for logical arrays. It specializes the shared logical reduction scaffold with the opposite short-circuit condition from `ALL`.

## Important APIs/data structures
- Includes `iparm.m4` and `ifunction_logical.m4`.
- Uses `ARRAY_FUNCTION(0, init, body, tail)` with an initial false result and a break on the first true element.

## Control flow
- Generation emits one implementation per supported logical/result kind pair.
- The runtime algorithm initializes `result = 0`, scans the array, and exits as soon as any element is true.

## Dependencies
- Depends on the logical reduction framework provided by `ifunction_logical.m4`.
- Generated code includes `libgfortran.h` and inherits descriptor traversal and export behavior from the shared macros.

## Integration points
- Fits into the same generated intrinsic family as `ALL` and `COUNT`.
- The template contributes only the intrinsic-specific predicate, leaving descriptor handling to shared infrastructure.

## Risks
- Semantics are easy to misread because the file contains only macro arguments; debugging usually requires understanding generated code and the common scaffold together.
- Shared-macro changes can affect result rank, mask behavior, or bounds checks without any edits in this file.

## Test/build signals
- Build coverage depends on successful expansion for each configured logical kind.
- Runtime confidence likely comes from `ANY` intrinsic tests that exercise short-circuit behavior and shape handling after M4 expansion.
