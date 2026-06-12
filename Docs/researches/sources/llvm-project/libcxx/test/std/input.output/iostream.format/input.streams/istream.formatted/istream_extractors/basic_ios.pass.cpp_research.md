# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream.formatted/istream_extractors/basic_ios.pass.cpp

## Purpose

This test validates the formatted input manipulator overload `operator>>(basic_ios<charT, traits>& (*)(basic_ios<charT, traits>&))`.

## Important APIs and Data Structures

Important local state is a template manipulator `f` that increments `f_called` and returns the stream as `basic_ios`. The external API under test is the stream extraction overload that accepts a function pointer manipulator and returns the stream.

## Control Flow

The test inserts `f` into a `std::istream`, verifies it is invoked once, and repeats for `std::wistream` when wide characters are available.

## Dependencies

It depends on `<istream>`, `<cassert>`, and `test_macros.h` for optional wide-character coverage.

## Integration Points

The file integrates with `[istream.extractors]` by checking that standard manipulator-style extraction dispatches to the supplied function instead of trying to parse stream input.

## Risks

The risk is overload-resolution or forwarding breakage, especially for wide streams and the distinction between `ios_base`, `basic_ios`, and `basic_istream` function pointer signatures.

## Test/Build Signals

A passing run compiles the intended overload and satisfies the `f_called == 1` assertion for the enabled character types.
