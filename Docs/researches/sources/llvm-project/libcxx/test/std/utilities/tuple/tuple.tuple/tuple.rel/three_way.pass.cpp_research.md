# Research: sources/llvm-project/libcxx/test/std/utilities/tuple/tuple.tuple/tuple.rel/three_way.pass.cpp

## Purpose
This libc++ conformance test checks tuple three-way comparison category and behavior. It exercises the standard library behavior with compile-time assertions, runtime assertions, or both.<tuple> template <class... Types> class tuple; template<class... TTypes, class... UTypes> auto operator<=>(const tuple<TTypes...>& t, const tuple<UTypes...>& u); template<tuple-like UTuple> friend const.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::tuple`, `operator==`, `operator<`, `operator<=>`, `std::pair`. Local helper types, aliases, or fixtures visible in this file are `tuple`, `CustomEquality`, `WeakSpaceship`, `NoSpaceship`, `SpaceshipNoEquals`, `CustomSpaceship`, `T1`, `T2`. These entities form the assertions for tuple relational comparison semantics.

## Control Flow
The file is a runtime/compile pass test. Control flow centers on `test`, `main`. It drives compile-time `static_assert` checks, runtime `assert` checks, `ASSERT_SAME_TYPE` type identity checks, constexpr evaluation paths.

## Dependencies
standard/library headers: `<array>`, `<cassert>`, `<compare>`, `<complex>`, `<limits>`, `<ranges>`, `<tuple>`, `<type_traits>`, `<utility>`; test-support headers or local helpers: `test_macros.h`.

## Integration Points
Integrates with libc++ tuple conformance coverage and guards tuple-like protocol behavior used by structured bindings, pair/array interop, ranges, and comparison algorithms.

## Risks
Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes; Tuple tests are template-heavy; small signature or constraint changes can silently alter SFINAE and structured-binding behavior; Runtime and constexpr paths must stay equivalent so the test does not validate only one evaluation mode.

## Test/Build Signals
normal `.pass.cpp` lit test: compile and execute unless lit annotations restrict it; uses compile-time assertions; uses runtime assertions; lit annotations include UNSUPPORTED: c++03, c++11, c++14, c++17.
