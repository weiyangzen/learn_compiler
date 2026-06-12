# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/comparedf2_test.c

## Purpose
This legacy double-precision comparison test checks the family of compiler-rt `*df2` comparison builtins against a precomputed table of floating-point relation outcomes.

## Important APIs/Data Structures
The file declares `__eqdf2`, `__gedf2`, `__gtdf2`, `__ledf2`, `__ltdf2`, `__nedf2`, and `__unorddf2`. `struct TestVector` stores operands plus expected return codes for each helper. `vectors[]` is a large table spanning NaNs, infinities, signed zeros, normals, and subnormals.

## Control Flow
`main()` iterates every `TestVector` and calls `test__cmpdf2()`. That helper invokes all declared comparison functions for the vector, checks each result against the stored reference value, prints a function-specific diagnostic on the first mismatch, and returns failure.

## Dependencies
The file uses `<stdio.h>` and compiler builtins/constants for NaN and infinity literals. Lit requires `librt_has_comparedf2`.

## Integration Points
The direct function declarations and `%librt` link test compiler-rt's exported double comparison helpers. This table-driven file overlaps with the newer representation-based comparison test but encodes explicit historical expectations.

## Risks
The large table is hand-generated and opaque compared with representation-based tests. It validates exact integer return values for the individual relation helpers, including unordered cases, so any ABI convention change would require table updates.

## Test/Build Signals
The lit run exits `0` only if all vectors pass. Failures print the helper name, operands using `%a`, observed result, and expected result.
