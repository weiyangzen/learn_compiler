# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream.rvalue/rvalue.pass.cpp

## Purpose

This test validates the rvalue `basic_istream` extractor template that forwards extraction and returns the original stream reference.

## Important APIs and Data Structures

It defines `testbuf<CharT>`, an `Int` type with friend extractors for narrow and wide streams, and an `A` type with a non-member `operator>>(std::istream&, A&&)` that flips a global `called` flag.

## Control Flow

`main` extracts `Int` from temporary `std::istream` and `std::wistream` objects, checks the returned reference aliases the original stream, and verifies the parsed value. It also confirms the forwarding extractor is not viable until a matching `A&&` extractor is available, then succeeds with a stringstream.

## Dependencies

It depends on `<istream>`, `<sstream>`, `<cassert>`, and `test_macros.h`.

## Integration Points

The file integrates with rvalue-stream support, guarding perfect forwarding, return-type behavior, and argument-dependent lookup for user-provided extractors.

## Risks

Risks include returning the wrong stream object, dropping value category information, breaking custom extractor lookup, or mishandling wide-character rvalue streams.

## Test/Build Signals

A passing run verifies reference identity, parsed numeric state, and the `called` flag behavior for custom extractor dispatch.
