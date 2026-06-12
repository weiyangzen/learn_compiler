# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/comparesf2_test.c

## Purpose
This legacy single-precision comparison test checks compiler-rt's `*sf2` comparison helper family using a precomputed vector table.

## Important APIs/Data Structures
The file declares `__eqsf2`, `__gesf2`, `__gtsf2`, `__lesf2`, `__ltsf2`, `__nesf2`, and `__unordsf2`. `struct TestVector` contains two `float` operands and expected return values for every helper. `vectors[]` covers NaNs, infinities, signed zeros, normal values, and subnormals.

## Control Flow
`main()` loops over `vectors[]` and calls `test__cmpsf2()` for each entry. The helper invokes every comparison builtin and returns immediately when any helper produces a value different from its reference.

## Dependencies
The test uses `<stdio.h>`, C hexadecimal floating constants, and builtins for NaN/infinity. Lit requires `librt_has_comparesf2`.

## Integration Points
It is linked with `%librt` and checks compiler-rt's single-precision comparison ABI symbols directly. It complements the newer bit-representation-based single-precision test.

## Risks
The large static table is not self-explanatory without the commented vector generator. It checks exact historical return codes, so changes in helper return conventions would surface as many table failures.

## Test/Build Signals
The test exits `0` when all vectors pass. Mismatches print the helper name, operands with `%a`, observed value, and expected value.
