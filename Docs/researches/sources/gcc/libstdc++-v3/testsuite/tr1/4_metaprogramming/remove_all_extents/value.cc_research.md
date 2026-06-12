# Research: sources/gcc/libstdc++-v3/testsuite/tr1/4_metaprogramming/remove_all_extents/value.cc

## Purpose
Runtime transformation test for `std::tr1::remove_all_extents`. It checks that the trait's nested `type` alias rewrites the sampled types exactly as TR1 requires.

## Important APIs/Data Structures
`std::tr1::remove_all_extents` and `std::tr1::is_same` are the main APIs. `VERIFY` compares the transformed `::remove_all_extents::type` against explicit expected types for built-ins and helper class types from `testsuite_tr1.h`.

## Control Flow
`test01()` enumerates representative type spellings, then asserts `is_same<...>::value` for each expected transformation result. `main()` runs that list of alias checks.

## Dependencies
This file includes `<tr1/type_traits>`, `<testsuite_hooks.h>`, `<testsuite_tr1.h>`.

## Integration Points
This file belongs to the TR1 metaprogramming regression suite for 4.7.3 Array modifications. It ties the public trait `std::tr1::remove_all_extents` to the shared libstdc++ testsuite harness so semantic regressions show up as assertion failures instead of only compile errors.

## Risks
The test proves the transformation on representative scalar, pointer, reference, function, and class cases only. It does not exhaustively cover arrays of unknown bound, member pointers with cv qualifiers, or compiler extensions.

## Test/Build Signals
Test/build signal: runtime test with `main()` calling `test01()`. Detected `VERIFY` assertions: 10. DejaGNU directives: none beyond normal execution.
