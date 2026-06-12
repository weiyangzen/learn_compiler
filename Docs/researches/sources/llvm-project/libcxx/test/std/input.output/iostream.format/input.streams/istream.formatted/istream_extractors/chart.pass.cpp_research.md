# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream.formatted/istream_extractors/chart.pass.cpp

## Purpose

This test validates formatted char and wchar_t character extraction using `operator>>(basic_istream<charT, traits>&&, charT& c)`.

## Important APIs and Data Structures

The local `testbuf<CharT>` derives from `std::basic_streambuf<CharT>` and exposes a fixed get area. The tested APIs are the rvalue-stream extractor overloads for single character-like values.

## Control Flow

It checks EOF/fail behavior on an empty buffer, extraction of the first non-whitespace character from `" a"`, `" b"`, and `" c"`, equivalent wide-character cases, and exception throwing on EOF for both `failbit` and `eofbit` masks.

## Dependencies

It depends on `<istream>`, `<streambuf>`, `<cassert>`, and `test_macros.h`. Wide-character and exception-specific cases are controlled by libc++ test macros.

## Integration Points

The test integrates with formatted extractor coverage for character values, including sentry whitespace skipping, EOF detection, failbit/eofbit propagation, and rvalue-stream forwarding.

## Risks

Regressions can appear as extracting whitespace instead of skipping it, failing to preserve the destination on EOF, incorrect exception triggering, or broken overload selection for signed and unsigned character aliases.

## Test/Build Signals

A passing `.pass.cpp` run executes the assertions for stream state, extracted value, and exception behavior in the enabled configuration.
