# Research: sources/llvm-project/libc/test/src/__support/str_to_fp_test.h

## Purpose
Provides the shared typed fixture used by `float`, `double`, and `long double` string-conversion internal tests.

## Important APIs/Data Structures
Defines `template <typename T> struct LlvmLibcStrToFloatTest`, `StorageType`, and helper methods `clinger_fast_path_test`, `clinger_fast_path_fails_test`, `eisel_lemire_test`, and `simple_decimal_conversion_test`.

## Control Flow
Each helper invokes one internal conversion algorithm, asserts whether an optional result exists, extracts mantissa and exponent, and compares them against expected raw values. The decimal helper also checks the returned error code.

## Dependencies
Includes `FPUtil/FPBits.h`, macro config, `str_to_float.h`, `uint128.h`, and `test/UnitTest/Test.h`.

## Integration Points
Centralizes exact-bit checks for the conversion algorithm tests so type-specific files only declare cases and expected encodings.

## Risks
Fixture assumptions mirror internal representation details. If `FPBits<T>::StorageType` or conversion result structures change, many tests will fail at compile time.

## Test/Build Signals
As a header, it has no standalone test. Build signal comes from all including tests successfully instantiating helpers for each floating type.
