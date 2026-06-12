# Research: sources/llvm-project/libc/test/src/stdlib/DivTest.h

## Purpose
`sources/llvm-project/libc/test/src/stdlib/DivTest.h` is a reusable typed fixture for testing C `div`-family functions. It centralizes quotient and remainder sign expectations so `div`, `ldiv`, and `lldiv` wrappers can share identical behavior checks.

## Important APIs/Data Structures
The important data structure is `template <typename IntType, typename ReturnType> class DivTest`, derived from `LIBC_NAMESPACE::testing::Test`. The important API is `simpleTest(DivFunc func)`, where `DivFunc` is `ReturnType(IntType, IntType)`, and the `LIST_DIV_TESTS` macro that emits a fixture and `TEST_F` case.

## Control Flow
`simpleTest` calls the supplied function with four sign combinations around `10` and `3`. It checks that quotient truncates toward zero and the remainder keeps the dividend sign through `.quot` and `.rem` fields.

## Dependencies
The header depends only on `test/UnitTest/Test.h` and on the including files to provide the concrete return structures and libc functions. It is listed as `HDRS` for the division tests in the `stdlib` CMake file.

## Integration Points
It integrates with `div_test.cpp`, `ldiv_test.cpp`, and `lldiv_test.cpp` by macro expansion, keeping their per-type files thin and consistent.

## Risks
The risk is limited coverage: this helper does not test zero divisors, exact division, largest values, or the minimum signed value. Because it assumes `.quot` and `.rem` members, it is tied to the C standard div result structures.

## Test/Build Signals
Build signal: all instantiations compile for the selected integer and return types. Test signal: the generated `SimpleTest<ReturnType>` case passes for all concrete div-family functions.
