# Research: sources/gcc/libstdc++-v3/testsuite/std/format/formatter/nonlocking.cc

## Purpose
Checks the trait `std::enable_nonlocking_formatter_optimization` for types that should be safe for the optimization.

## Important APIs/Data Structures
Important APIs are `std::enable_nonlocking_formatter_optimization`, `std::basic_string`, and `std::basic_string_view`; local `MyTraits` and `MyAlloc` prove the trait works across custom trait/allocation parameters too.

## Control Flow
`testCharacters<CharT>` asserts the trait for characters, character pointers, fixed-size character arrays, strings, and string views; `testAll` adds scalars and pointer categories and invokes the character helper for `char` and optionally `wchar_t`.

## Dependencies
It includes `<format>` and `<string>`.

## Integration Points
This is a compile-time traits check for a performance-oriented formatting extension point introduced in newer standard modes.

## Risks
Because the test is purely trait-based, it cannot reveal runtime locking mistakes if the trait values remain unchanged.

## Test/Build Signals
Compile success with every `static_assert` holding is the intended signal.
