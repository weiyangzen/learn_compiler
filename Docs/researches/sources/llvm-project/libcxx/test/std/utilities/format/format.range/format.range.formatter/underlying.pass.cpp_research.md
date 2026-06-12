# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.formatter/underlying.pass.cpp

## Purpose
Tests the `underlying()` accessors on `std::range_formatter`.

## Important APIs and Data Structures
Uses `std::range_formatter<int, CharT>`, `std::formatter<int, CharT>`, `std::same_as`, and `noexcept` static assertions.

## Control Flow
`test_underlying` checks both mutable and const formatters: the non-const accessor returns `std::formatter<int, CharT>&`, the const accessor returns `const std::formatter<int, CharT>&`, and both are `noexcept`.

## Dependencies
Includes `<format>` with range containers and test helpers including `format.functions.common.h`, `make_string.h`, `platform_support.h`, `test_iterators.h`, `test_format_context.h`, `assert_macros.h`, `concat_macros.h`, and `test_macros.h` depending on the file.

## Integration Points
These files cover the public C++23 `std::range_formatter<T, charT>` API and the `range-default-formatter` sequence path that containers use internally. They connect parser state, formatter state mutators, element formatter forwarding, range iteration, and `basic_format_context` output iterators.

## Risks
The main risks are incorrect parsing of range-level versus element-level specs, failure to call the underlying element formatter's `parse`, mishandling custom separators/brackets, and accepting invalid specs with the wrong diagnostic path. Iterator category and borrowed range assumptions are also indirectly exercised by the helper header.

## Test and Build Signals
Most files are C++23-only with `GCC-ALWAYS_INLINE-FIXME`; format-function drivers also XFAIL on missing floating-point `to_chars` or LLVM libc support. Passing signals include exact formatted strings, exception checks, `noexcept` and reference-type `static_assert`s, and constexpr parse/setter checks where present.
