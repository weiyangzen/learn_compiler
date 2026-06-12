# Research: sources/llvm-project/libcxx/include/__charconv/to_chars_floating_point.h

## Purpose

Declares exported C++17 floating-point `to_chars` overloads.

## Important APIs and Data Structures

Provides overloads for `float`, `double`, and `long double` with default formatting, `chars_format`, and `chars_format` plus precision. All return `to_chars_result` and are marked with floating charconv availability/export annotations.

## Control Flow

This header only declares the ABI functions; formatting algorithms live out of line in the library.

## Dependencies

Depends on `chars_format`, `to_chars_result`, config, and ABI availability macros.

## Integration Points

Forms the public floating formatting surface for `<charconv>` and links callers to libc++'s compiled floating conversion implementation.

## Risks

Signature or annotation mismatches affect ABI and deployment. Long double behavior is platform-sensitive and must match the linked implementation.

## Test/Build Signals

Build and link tests should call every overload. Runtime tests should cover default, fixed, scientific, general, hex, precision variants, small buffers, NaN/inf, and long double platform cases.
