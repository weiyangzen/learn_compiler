# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/input.streams/istream.formatted/istream.formatted.arithmetic/long_double.pass.cpp

## Purpose
This formatted-input test validates `basic_istream::operator>>` for `long_double` values. It checks sentry behavior, numeric conversion, EOF/failbit state, overflow handling, and exception masks.

Standard synopsis cues from the file: `<istream>` `template <class charT, class traits = char_traits<charT> >` `class basic_istream;` `operator>>(long double& val);`.

## Important APIs/data structures
Important APIs/data structures include local test routines `testbuf`, `main`; helper data structures `testbuf`; type aliases or typedefs including `std::basic_string<CharT> string_type`, `std::basic_streambuf<CharT> base`; custom `basic_streambuf` test buffers and standard stream state APIs.

## Control flow
The test executes independent extraction cases: null buffer failure, successful parse, whitespace handling, overflow or underflow, wide-character coverage when enabled, and exception-mask behavior for `failbit` or `eofbit`.

## Dependencies
direct includes `<istream>`, `<cassert>`, `<streambuf>`, `"test_macros.h"`; libc++ test macros for dialect, exception, wide-character, and noexcept checks.

## Integration points
It integrates with the libc++ iostream conformance suite and exercises the interaction among stream buffers, locales, sentry/state management, and formatted input/output facets.

## Risks
locale availability, wide-character support, and implementation-defined numeric conversion edges can make failures platform-sensitive; stream state bits and exception masks must be asserted precisely because a correct value with wrong `failbit`/`eofbit` behavior is still nonconforming.

## Test/build signals
18 assertion-style checks in 123 source lines; passing run requires correct formatted I/O state transitions and any declared locale feature.
