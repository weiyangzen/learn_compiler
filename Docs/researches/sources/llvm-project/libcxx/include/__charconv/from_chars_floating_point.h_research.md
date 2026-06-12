# Research: sources/llvm-project/libcxx/include/__charconv/from_chars_floating_point.h

## Purpose

Declares and wraps libc++ floating-point `from_chars` support for `float` and `double`.

## Important APIs and Data Structures

Defines internal `__from_chars_result<_Fp>` holding `ptr`, `ec`, and parsed `value`; declares exported `__from_chars_floating_point`; provides internal `__from_chars` wrapper and public `from_chars` overloads for `float` and `double` with `chars_format`.

## Control Flow

Public overloads call `std::__from_chars`, which calls the exported parser, writes the parsed value only when `ec` is clear, and returns a standard `from_chars_result`.

## Dependencies

Depends on charconv format/result headers, assertions, `ptrdiff_t`, `errc`, ABI availability macros, and the out-of-line floating parser implementation.

## Integration Points

Part of public `<charconv>` floating parsing. The exported function centralizes the actual algorithm and ABI boundary while this header supplies inline overloads.

## Risks

Value assignment must not occur on errors. Availability annotations and extern template declarations must match the compiled library, or users can see link or deployment failures.

## Test/Build Signals

Tests should cover successful float/double parses, invalid and out-of-range inputs, pointer positions, all `chars_format` modes, and availability/link tests for the exported parser.
