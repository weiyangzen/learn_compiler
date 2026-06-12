# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream/istream.cons/copy.verify.cpp

## Purpose

This test validates the `basic_istream` constructor contract for deleted copy constructor and copy assignment.

## Important APIs and Data Structures

The runtime files use `testbuf<CharT>` and sometimes a derived `test_istream<CharT>` to expose protected construction. The compile-fail file uses a derived type solely to name the deleted copy operations. Observed state includes stream buffer identity, formatting defaults, locale, and `gcount()`.

## Control Flow

It derives `test_istream` from `std::basic_istream<char>` and intentionally calls the deleted copy constructor and copy assignment operator with expected-error annotations.

## Dependencies

It depends on `<istream>` and `<cassert>`; runtime files also include `<streambuf>` and `test_macros.h`, while the verify test includes `<type_traits>` for the compile-test environment.

## Integration Points

The file integrates with `[istream.cons]`, protecting object construction semantics used by all input stream specializations.

## Risks

Risks include accidentally enabling copying, moving the stream buffer pointer to the wrong object, failing to initialize `gcount()`, or setting different defaults for wide streams.

## Test/Build Signals

The signal is either a passing runtime `.pass.cpp` assertion set or, for `.verify.cpp`, expected compiler diagnostics for deleted copy construction and assignment.
