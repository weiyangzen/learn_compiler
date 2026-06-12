# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream.manip/ws.pass.cpp

## Purpose

This test validates the `std::ws` input manipulator for consuming leading whitespace without extracting the following non-whitespace character.

## Important APIs and Data Structures

The local `testbuf<CharT>` supplies fixed input through `std::basic_streambuf`. The API under test is `ws(basic_istream<charT, traits>&)`, invoked for `std::istream` and optionally `std::wistream`.

## Control Flow

`main` applies `std::ws` to strings with leading spaces and checks that `peek()` sees the first non-space. It also checks streams containing only whitespace or empty input, distinguishing EOF without `failbit` from null stream buffer failure, and verifies exception behavior when `eofbit` is in the exception mask.

## Dependencies

It depends on `<istream>`, `<streambuf>`, `<cassert>`, and `test_macros.h`.

## Integration Points

The test integrates with manipulator coverage for input streams and the sentry whitespace rules used by formatted extraction.

## Risks

The risk is incorrect state-bit handling: `std::ws` should set EOF when it consumes to end but not fail solely because the input ended, while construction on a bad stream must fail.

## Test/Build Signals

A passing run verifies `good()`, `eof()`, `fail()`, `peek()`, and exception outcomes for narrow and enabled wide-character streams.
