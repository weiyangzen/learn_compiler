# Research: sources/llvm-project/libcxx/include/__format/formatter_string.h

## Purpose
This header implements formatter specializations for character strings, string views, string objects, character arrays, and character pointers. It supports ordinary string formatting, width/precision, and C++23 debug escaped string formatting.

## Important APIs/Data Structures
- `__formatter_string<CharT>` owns a string-field parser with default left alignment.
- `parse` validates string presentation types with `__process_display_type_string`.
- `format(basic_string_view<CharT>, Context&)` writes escaped debug strings or normal strings.
- Specializations cover `const CharT*`, `CharT*`, `CharT[N]`, `basic_string<CharT>`, and `basic_string_view<CharT>`.
- Narrow strings formatted with `wchar_t` contexts are explicitly disabled.
- C++23 nonlocking optimization flags are enabled for standard string categories.

## Control Flow
Parsing consumes the string format spec. Formatting canonicalizes all string-like inputs to `basic_string_view<CharT>` so the common base can handle width, precision, and escaping. Character pointers compute length through a string view constructor; arrays search for a terminating null within the bounded array and assert if missing; strings and string views drop custom traits/allocators into the canonical view.

## Dependencies
The header depends on assertions, format concepts, parse context, primary formatter, output helpers, parser specs, escaped-output helpers, strings, string views, and `cstddef`.

## Integration Points
`format_arg_store` stores strings and arrays as string-view alternatives, and `format_functions.h` includes this specialization for standard formatting. Debug escaped output integrates with Unicode escaping tables and the write-escaped layer.

## Risks
Pointer inputs must be non-null; the argument constructor is expected to prevent invalid pointers. Bounded arrays must contain a null terminator. Canonicalizing through `basic_string_view` drops traits and allocator behavior intentionally. Wide contexts must keep narrow string specializations disabled.

## Test/Build Signals
Tests should cover pointers, arrays, `std::string`, `std::string_view`, custom traits/allocators, precision truncation, Unicode width, debug escaped strings, null pointer diagnostics, non-null-terminated array assertions, wide string formatting, disabled narrow-to-wide string cases, and C++23 nonlocking flags.
