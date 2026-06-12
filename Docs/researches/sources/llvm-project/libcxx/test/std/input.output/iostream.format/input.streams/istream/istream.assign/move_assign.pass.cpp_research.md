# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream/istream.assign/move_assign.pass.cpp

## Purpose

This test validates `basic_istream::operator=(basic_istream&&)` for `std::basic_istream`.

## Important APIs and Data Structures

`testbuf<CharT>` supplies concrete stream buffers, and `test_istream<CharT>` derives from `std::basic_istream<CharT>` to expose the protected operation under test. Observed state includes `rdbuf`, `tie`, `fill`, `rdstate`, `exceptions`, `flags`, `precision`, and locale name.

## Control Flow

It defines `test_istream<CharT>` to expose protected move assignment, move-assigns between streams with distinct buffers, and verifies both stream buffers and default formatting state remain as expected. The same checks run for `wchar_t` streams when wide characters are enabled.

## Dependencies

It depends on `<istream>`, `<streambuf>`, `<cassert>`, and `test_macros.h`.

## Integration Points

The file integrates with stream object lifetime and assignment coverage, ensuring move/swap operations respect `basic_ios` state and the rule that the stream buffer pointer is not blindly exchanged through the base operation.

## Risks

Risks include accidentally swapping stream buffers, corrupting base formatting state, mishandling moved-from stream invariants, or diverging narrow and wide stream initialization.

## Test/Build Signals

A passing run verifies all expected default state fields after the operation for the enabled character types.
