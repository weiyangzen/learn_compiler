# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/at.cc

## Purpose
Validates the checked-indexing `mdspan::at` API added for newer standards, including pack, array, and span overloads.

## Important APIs/Data Structures
Uses `valid_at`, `layout_left::mapping`, `mdspan::at`, and the custom integer-like wrappers from `int_like.h` to distinguish accepted and rejected argument categories.

## Control Flow
For each integer-like flavor, the test fills a 3x5x7 view, reads it back through the enabled `at` overloads, rejects disabled overloads with `static_assert`, and verifies `std::out_of_range` on bad indices when exceptions are usable.

## Dependencies
System/library headers: <mdspan>, <testsuite_hooks.h>, <stdexcept>. Local test helpers: "int_like.h".

## Integration Points
This is the checked-access counterpart to raw indexing coverage in `mdspan.cc`; it also proves that overload constraints track the same integer-like rules as the unguarded indexing APIs.

## Risks
Exception-path coverage depends on constexpr-exception support, so some negative behavior is only exercised at runtime on compatible configurations.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++26 } }
