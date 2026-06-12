# Research: sources/llvm-project/libcxx/test/std/ranges/range.req/range.range/borrowed_range.compile.pass.cpp

## Purpose
This compile-only test validates the `std::ranges::borrowed_range` concept. It checks which references, arrays, views, and opt-in types can safely return iterators from temporaries.

## Important APIs/Data Structures
The important API is the `std::ranges::borrowed_range` concept and the `enable_borrowed_range` customization variable. The file uses small local range types and cv/ref-qualified forms to exercise the rules.

## Control Flow
The file is a sequence of `static_assert` checks. There is no runtime path; compilation encodes the expected truth table.

## Dependencies
It depends on `<ranges>`, concept support, and likely test iterator/range helpers. Its behavior depends on the standard library's treatment of references and `enable_borrowed_range`.

## Integration Points
Borrowed range status determines whether algorithms return iterators/subranges or `std::ranges::dangling`. This test connects core range concepts to dangling-prevention utilities.

## Risks
Incorrect cv/ref propagation or mishandling specialization of `enable_borrowed_range` can break the concept. Another risk is accepting non-range types as borrowed ranges through an overbroad constraint.

## Test/Build Signals
The signal is compile success. A failed assertion marks a concept truth-table regression.
