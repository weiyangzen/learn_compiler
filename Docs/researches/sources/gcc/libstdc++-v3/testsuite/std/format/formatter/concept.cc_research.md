# Research: sources/gcc/libstdc++-v3/testsuite/std/format/formatter/concept.cc

## Purpose
Validates the C++23 `std::formattable` concept for built-ins and custom formatter specializations with differing context generality.

## Important APIs/Data Structures
Important APIs are `std::formattable`, `std::formatter<S>`, and `std::formatter<T>` where `T`'s formatter only accepts `std::format_context` and therefore should not model the generic concept.

## Control Flow
`test_concept` is a block of `static_assert`s covering built-in `char`/`wchar_t` combinations plus user types `S`, `T`, and `U`, distinguishing generic formatter support from missing or overly narrow specializations.

## Dependencies
It includes `<format>` only and requires `c++23` mode.

## Integration Points
This is the concept-level conformance test for the formatter ecosystem introduced in newer language modes.

## Risks
The distinction between a specific `std::format_context` formatter and a generic context formatter is subtle and easy to break when refactoring formatter constraints.

## Test/Build Signals
Successful compilation with all `formattable` assertions satisfied is the test signal.
