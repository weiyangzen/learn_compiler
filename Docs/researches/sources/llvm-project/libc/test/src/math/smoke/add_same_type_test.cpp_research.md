# Research: sources/llvm-project/libc/test/src/math/smoke/add_same_type_test.cpp

## Purpose
Instantiates the shared addition smoke tests for same-type generic floating-point addition.

## Important APIs/Data Structures
Includes `AddTest.h`, defines `ADD_FUNC(T)` as `LIBC_NAMESPACE::fputil::generic::add<T, T>`, and expands `LIST_ADD_SAME_TYPE_TESTS` for supported types.

## Control Flow
There is no handwritten test body here; macro expansion generates the addition test cases for double, float, long double, and conditionally float16/float128.

## Dependencies
Uses `src/__support/FPUtil/generic/add_sub.h` and type availability macros from `src/__support/macros/properties/types.h`.

## Integration Points
Connects the generic add/sub implementation to the reusable `AddTest.h` smoke-test matrix.

## Risks
Coverage depends on the included shared test header and compile-time type feature macros; unsupported types are intentionally omitted.

## Test/Build Signals
Build success verifies template availability for each enabled type, while generated runtime tests validate same-type addition semantics.
