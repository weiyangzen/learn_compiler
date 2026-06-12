# Research: sources/llvm-project/libc/test/src/__support/FPUtil/dyadic_float_test.cpp

## Purpose
This file tests `fputil::DyadicFloat<N>` construction, conversion back to native floating types, and fast arithmetic helpers. It also checks edge conversions around subnormal, normal, overflow, and underflow boundaries.

## Important APIs/Data Structures
The key aliases are `DyadicFloat<128>`, `<192>`, and `<256>`. Tests use `Sign`, `FPBits<Type>`, `quick_add`, and `quick_mul`. The `TEST_EDGE_RANGES` macro maps native floating types to a dyadic width based on `FPBits<Type>::STORAGE_LEN`.

## Control Flow
Basic conversions create dyadic values from explicit sign/exponent/mantissa and native literals, then compare casts to `float` and `double`. Quick add/mul tests build large precision operands, run the helper, and compare to native double arithmetic under all rounding modes. Edge range tests construct dyadic values from min/max/subnormal native values and adjust exponents to trigger expected halving, underflow to zero, and overflow to infinity.

## Dependencies
It depends on `dyadic_float.h`, `big_int.h`, target type properties, libc FP matchers, the unit test framework, and MPFR utilities. Native floating type availability controls the optional `float16` edge test.

## Integration Points
`DyadicFloat` is a high-precision internal type used in libc numeric algorithms. These tests connect its integer-backed representation to `FPBits` boundaries and native conversions used by math implementations.

## Risks
The arithmetic checks compare against native double for selected examples, so they are not exhaustive precision proofs. Edge tests mutate public `exponent` fields directly, which is useful for boundary testing but couples the tests to representation details.

## Test/Build Signals
Passing shows that dyadic construction, fast add/mul, rounding-aware conversion, and boundary handling remain aligned with native floating expectations for configured types.
