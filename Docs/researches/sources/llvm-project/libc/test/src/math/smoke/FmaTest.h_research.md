# Research: sources/llvm-project/libc/test/src/math/smoke/FmaTest.h

## Purpose
This header defines reusable smoke tests for fused multiply-add variants, including same-type and narrowing output/input combinations.

## Important APIs/Data Structures
- `FmaTestTemplate<OutType, InType = OutType>` derives from `FEnvSafeTest`.
- `FmaFunc` is `OutType (*)(InType, InType, InType)`.
- Separate `OutConstants` and `InConstants` provide typed special constants and raw-bit helpers.
- `LIBC_NAMESPACE::fputil::cast` converts output-boundary values into the input type.
- `LIST_FMA_TESTS` and `LIST_NARROWING_FMA_TESTS` generate concrete tests.

## Control Flow
`test_special_numbers` checks zeros, infinities, invalid infinity-zero products, underflow rounding up and down, narrowing-only denormal behavior, overflow consistency across equivalent expressions, and exact cancellation under all rounding modes with downward producing negative zero.

## Dependencies
The header depends on `FPUtil/cast.h`, `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `fma*`, `ffma*`, `dfma*`, `f16fma*`, and `bf16fma*` smoke tests can instantiate this template for their type signatures. It guards fused semantics that are sensitive to intermediate precision and final rounding.

## Risks
The boundary arithmetic uses shifts and raw storage constants that are type-width sensitive. Narrowing cases are conditionally compiled with `if constexpr`, so coverage changes by instantiation. The test focuses on special and boundary cases, not broad random FMA accuracy.

## Test/Build Signals
Passing generated tests indicate correct FMA special-value handling, underflow/overflow boundary behavior, type conversion behavior, and signed-zero results for exact cancellation under rounding modes.
