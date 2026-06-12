# Research: sources/gcc/libstdc++-v3/testsuite/tr1/4_metaprogramming/integral_constant/true_false_value.cc

## Purpose
Runtime value test for `std::tr1::true_type` and `std::tr1::false_type`. It confirms that the aliases evaluate to the expected boolean constants directly and through their nested `type` aliases.

## Important APIs/Data Structures
`std::tr1::true_type`, `std::tr1::false_type`, and `VERIFY` are the only moving parts.

## Control Flow
`test01()` reads `::value` from the aliases and again from `type::value`, asserting `true` for the positive alias and `false` for the negative alias. `main()` just runs that check bundle.

## Dependencies
This file includes `<tr1/type_traits>`, `<testsuite_hooks.h>`. Shared test harness pieces such as `VERIFY` come from the testsuite headers when they are included.

## Integration Points
This is the behavioral companion to the compile-only typedef checks for the most primitive TR1 trait aliases.

## Risks
The test is intentionally small and does not probe conversion operators or use of non-bool `integral_constant` specializations.

## Test/Build Signals
Test/build signal: runtime test with `test01`, `main`, `test01`. Detected `VERIFY` assertions: 4. DejaGNU directives: none beyond normal execution.
