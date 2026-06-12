# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/output.streams/ostream.formatted/ostream.formatted.print/print.pass.cpp

## Purpose

This C++23-and-later test validates `std::print(ostream&, format_string, Args&&...)` for ostream output.

## Important APIs and Data Structures

Important local APIs are `test_file`, which writes to a `std::stringstream` and compares output; `test_sentry_failure`; `test_format_exception`; `test_write_failure`; and `test_stream_formatting`. It also consumes shared cases from `print_tests.h` and uses `test_format_string` to keep format strings checked.

## Control Flow

`main` runs common print cases, then verifies sentry construction failures take precedence over formatting, runtime `std::format_error` propagates without setting stream error bits, write failures become `ios_base::failure` according to the exception mask, and stream width/fill settings do not pad print output or reset width.

## Dependencies

It depends on `<ostream>`, `<sstream>`, `<cassert>`, `assert_macros.h`, `concat_macros.h`, `print_tests.h`, `test_format_string.h`, and `test_macros.h`. Lit annotations disable pre-C++23 modes, no-filesystem configurations, and known unsupported availability cases.

## Integration Points

The test integrates the C++23 print facility with iostream sentry construction, locale-aware formatting through `vformat(os.getloc(), ...)`, stream buffer writing, and libc++ format test infrastructure.

## Risks

Risks include doing output before format validation in the wrong order, swallowing `format_error`, setting `badbit` for formatting failures, treating `std::print` like formatted insertion with width/fill padding, or mishandling embedded NUL output.

## Test/Build Signals

A passing run proves the shared formatting cases and the stream-error precedence checks. Build signals include honoring the UNSUPPORTED/XFAIL lit annotations and compiling only in supported C++23-or-newer configurations.
