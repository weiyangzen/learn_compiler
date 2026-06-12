# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/saturation/sub.cc

## Purpose
- This file tests the C++26 saturation arithmetic surface in <numeric> and <version> through the scenario encoded in `sub.cc`. It is a compile-only conformance probe for declarations, constexpr support, or overload availability.

## Important APIs/Data Structures
- Primary interfaces: `std::saturating_sub, std::same_as<T>, std::numeric_limits<int>::max, std::numeric_limits<int>::min, std::numeric_limits<short>::max, std::numeric_limits<short>::min, std::numeric_limits<unsigned>::max, and std::numeric_limits<unsigned`.
- Assertion/diagnostic hooks: `static_assert`.
- Harness directives set the test mode: `{ dg-do compile { target c++26 } }`.

## Control Flow
- There is no meaningful runtime dispatcher; the translation unit itself is the test by compiling, linking, or preprocessing under the dg harness.

## Dependencies
- Direct headers: `numeric and limits`.

## Integration Points
- The integration surface is the new arithmetic entry points and their associated feature-test macros advertised by the standard headers.

## Risks
- The main risk is treating a very small regression or compile probe as broader coverage than the file actually provides.

## Test/Build Signals
- dg directives: `{ dg-do compile { target c++26 } }`.
- The build signal is successful compilation or linking of the probed surface with no runtime evidence required.
