# Research: sources/gcc/libstdc++-v3/testsuite/tr1/4_metaprogramming/is_convertible/value.cc

## Purpose
Runtime semantic test for the TR1 relationship trait `std::tr1::is_convertible`. It checks representative positive and negative type pairs so the trait's boolean answer reflects the intended relationship rather than just compiling.

## Important APIs/Data Structures
`std::tr1::is_convertible` is driven through the shared `__gnu_test::test_relationship` helper from `testsuite_tr1.h`, with `VERIFY` turning each expected relationship result into a testsuite assertion. The file also uses representative helper types from `testsuite_tr1.h` where needed.

## Control Flow
`test01()` walks a matrix of source and destination or base and derived types, asserting both success and failure cases. `main()` calls that function directly, so every listed pair contributes to the runtime pass/fail result.

## Dependencies
This file includes `<tr1/type_traits>`, `<testsuite_hooks.h>`, `<testsuite_tr1.h>`.

## Integration Points
This file belongs to the TR1 metaprogramming regression suite for 4.6 Relationships between types. It ties the public trait `std::tr1::is_convertible` to the shared libstdc++ testsuite harness so semantic regressions show up as assertion failures instead of only compile errors.

## Risks
The matrix is broad but still example-based. A trait implementation could pass these sampled relationships while still mishandling rarer forms such as cv-ref combinations, inaccessible bases, or compiler-specific extensions.

## Test/Build Signals
Test/build signal: runtime test with `main()` calling `test01()`. Detected `VERIFY` assertions: 43. DejaGNU directives: none beyond normal execution.
