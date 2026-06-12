# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_aggregate/value.cc

## Purpose
This compile-time C++17 trait matrix validates `std::is_aggregate` using the standard testsuite fixture types and helper predicates. The file is the main semantic coverage point for this trait family and uses `static_assert`-based positive and negative cases rather than runtime logic.

## Important APIs/Data Structures
- Primary APIs: `std::is_aggregate_v`, `std::is_aggregate`, `test_category`.
- Supporting headers: Provides `test_category`, `test_property`, and `test_relationship` helpers plus canonical fixture types such as `ClassType`, `AbstractClass`, `DerivedType`, and conversion/assignment probes. Supplies tuple-like aggregate shapes used to contrast aggregate and non-aggregate cases.

## Control Flow
The main control path lives in `test01()`. Those functions do not perform meaningful runtime work; they exist to group `static_assert` checks so that successful compilation is the test oracle.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++17.
- Direct headers: `type_traits`, `testsuite_tr1.h`, `tuple`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_aggregate` contract exposed from `<type_traits>`.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- The file is mostly compile-time sampling. If the underlying trait fails in a shape not represented by these fixture types, this specific test will not notice it.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++17 } }`.
- Compile-time assertions: 27 `static_assert` check(s).
