# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream.formatted/istream_extractors/istream.pass.cpp

## Purpose

This test validates the formatted input manipulator overload `operator>>(basic_istream<charT, traits>& (*)(basic_istream<charT, traits>&))`.

## Important APIs and Data Structures

Important local state is a template manipulator `f` that accepts and returns `basic_istream<CharT>&`. The external API under test is the stream extraction overload that accepts a function pointer manipulator and returns the stream.

## Control Flow

The test applies `f` to `std::istream`, verifies one call, and repeats for `std::wistream` when supported.

## Dependencies

It depends on `<istream>`, `<cassert>`, and `test_macros.h` for optional wide-character coverage.

## Integration Points

The file integrates with `[istream.extractors]` by checking that standard manipulator-style extraction dispatches to the supplied function instead of trying to parse stream input.

## Risks

The risk is overload-resolution or forwarding breakage, especially for wide streams and the distinction between `ios_base`, `basic_ios`, and `basic_istream` function pointer signatures.

## Test/Build Signals

A passing run compiles the intended overload and satisfies the `f_called == 1` assertion for the enabled character types.
