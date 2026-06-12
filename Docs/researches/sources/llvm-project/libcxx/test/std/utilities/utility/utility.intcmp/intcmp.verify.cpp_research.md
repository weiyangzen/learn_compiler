# Research: sources/llvm-project/libcxx/test/std/utilities/utility/utility.intcmp/intcmp.verify.cpp

## Purpose
This libc++ conformance test covers negative constraints for integer comparison helpers. It proves `cmp_*` and `in_range` reject non-integer, enum, byte, character, and boolean-like operands as required. It belongs to the listed source slice and focuses on the public standard-library contract rather than implementation internals.

## Important APIs/Data Structures
The important public surface is `std::cmp_equal`, `std::cmp_not_equal`, `std::cmp_less`, `std::cmp_less_equal`, `std::cmp_greater`, `std::cmp_greater_equal`, `std::in_range`. The test data is built from small local probe types and compile-time traits; local scaffolding includes local helper types `T`, `U`, `R`, `NonEmptyT`, `ColorT`, `EmptyT`; helper functions `NonEmptyT`, `int`, `test`, `test_char8t`, `test_uchars`. These declarations are conformance probes, not reusable production APIs.

## Control Flow
Control flow is intentionally negative: declarations instantiate the forbidden form and Clang verify comments expect 60 diagnostic marker(s), so successful testing means the source does not compile silently. The assertions and template checks are organized as independent scenarios so a failure points at one overload family or trait requirement.

## Dependencies
Standard and test dependencies are `<utility>`, `<cstddef>`, `"test_macros.h"`. Test-support headers provide macros/archetypes through `test_macros.h`. Lit metadata: UNSUPPORTED: c++03, c++11, c++14, c++17.

## Integration Points
It integrates with the `<utility>` C++20 integer comparison subclause and the wider libc++ numeric-boundary test matrix. The file contributes one narrow signal under `sources/llvm-project/libcxx/test/std/utilities/utility/utility.intcmp` and should be interpreted together with neighboring pass/verify tests for the same standard subclause.

## Risks
Integer comparison helpers are vulnerable to signed/unsigned boundary mistakes and accidental acceptance of non-integer-like types. The tests protect against reintroducing usual-arithmetic-conversion bugs that C++20 helpers were designed to avoid.

## Test/Build Signals
Test kind: negative `.verify.cpp` diagnostic test. Lit gates: UNSUPPORTED: c++03, c++11, c++14, c++17. Signal strength: 60 expected diagnostic marker(s); source size is 147 line(s).
