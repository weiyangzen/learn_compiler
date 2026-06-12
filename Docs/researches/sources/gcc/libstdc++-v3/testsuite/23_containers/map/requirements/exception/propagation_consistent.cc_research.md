# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/map/requirements/exception/propagation_consistent.cc

## Purpose
This test targets `sources/gcc/libstdc++-v3/testsuite/23_containers/map/requirements/exception/propagation_consistent.cc` within the libstdc++ testsuite. It focuses on runtime execution coverage, exception-safety requirement. The file acts as a minimal regression probe for a specific library contract.

## Important APIs/Data Structures
Primary library surface: std::map. Relevant local types and aliases include __gnu_cxx::throw_allocator_limit, __gnu_cxx::throw_value_limit, __gnu_test::propagation_consistent, std::less, std::map, std::map<key_type, key_type, compare_type, allocator_type>, std::pair. Testsuite helpers come from exception/safety.h. Entry points/helpers defined in the file: main.

## Control Flow
Execution is organized around main. `main` is the direct harness for the regression and has no external input.

## Dependencies
Direct headers: map, exception/safety.h. Harness directives constrain execution via // { dg-do run { target c++11 } }. Exception tests delegate throwing-value/throwing-allocator scenarios to the shared safety harness instead of hand-rolling fault injection.

## Integration Points
The file integrates with `std::map` and often with auxiliary facilities such as transparent comparators, node handles, allocators, CTAD, or debug iterators.

## Risks
The file is narrowly scoped by design, so it should be read as regression coverage for a specific contract edge rather than exhaustive behavioral proof.

## Test/Build Signals
DejaGnu directives present: // { dg-do run { target c++11 } }; // { dg-require-cstdint "" }. A pass requires successful build and clean execution with no failed `VERIFY`, `abort`, or debug assertion. Language mode requirements include c++11.
