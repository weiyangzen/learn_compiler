# Research: sources/llvm-project/libcxx/test/std/strings/string.view/string.view.hash/char_type.hash.verify.cpp

## Purpose
This negative libc++ test verifies that `std::hash<basic_string_view<CharT, Traits>>` is only enabled for the standard `std::char_traits<CharT>` specializations, not arbitrary traits classes with the same shape.

## Important APIs/Data Structures
The file defines a custom `trait<CharT>` that mimics character-traits members, then aliases `std::basic_string_view<CharT, trait<CharT>>`. It attempts to instantiate `std::hash<strv_t>` and expects compilation errors.

## Control Flow
The templated `test` function constructs the disallowed hash type for `char`, `wchar_t`, `char16_t`, `char32_t`, and conditionally `char8_t`. `main` invokes all relevant instantiations.

## Dependencies
Dependencies are `<string_view>`, `<string>` for stream position/state types, and `test_macros.h` for standard-version and feature macros.

## Integration Points
The `.verify.cpp` file integrates with libc++'s expected-diagnostics testing. It protects the library hash specialization policy for string views.

## Risks
If libc++ accidentally enables hashing for non-standard traits, user-defined traits could become hashable inconsistently with specification and ABI expectations. Diagnostic count differs for `char8_t`, so the test includes conditional expected-error annotations.

## Test/Build Signals
This is a compile-fail verify test. Passing means the compiler emits the expected errors and the expected diagnostics match.
