# Research: sources/llvm-project/flang-rt/unittests/Runtime/NumericalFormatTest.cpp

## Purpose
This large unit test validates formatted and list-directed numerical I/O. It covers internal output, internal input, descriptors, real and integer edit descriptors, rounding modes, decimal comma, hexadecimal real editing, overflow/underflow behavior, and the F2023 `AT` edit descriptor.

## Important APIs/data structures
Helpers include `CompareFormattedStrings`, `CompareFormatReal`, and `CompareFormatInteger`. Runtime APIs include `BeginInternalFormattedOutput`, `BeginInternalArrayFormattedOutput`, `BeginInternalListInput`, `BeginInternalListOutput`, `BeginInternalFormattedInput`, `OutputAscii`, `OutputInteger*`, `OutputLogical`, `OutputReal*`, `OutputComplex32`, `OutputDescriptor`, `InputComplex32`, `InputReal64`, `SetDecimal`, `EnableHandlers`, `GetIoMsg`, and `EndIoStatement`. Descriptor-based output uses `StaticDescriptor` and `CFI_section`.

## Control flow
Early tests build formatted output buffers and assert exact strings. Real-format tests iterate over large tables of format strings, raw double bit patterns, and expected results. Integer-format tests do the same for `I` and `G` editing. Input tests read text into a `double` union and compare raw `uint64_t` bits and expected I/O status codes.

## Dependencies
The file depends on `CrashHandlerFixture.h`, runtime descriptor and I/O headers, gtest, and standard tuple/array/string utilities. It uses I/O status constants such as `IostatRealInputOverflow`, `IostatBadRealInput`, and `IostatErrorInFormat`.

## Integration points
This is a broad integration test for Flang's I/O formatting engine. It ties format parsing, edit descriptor dispatch, numeric conversion, record advancement, descriptor output, rounding mode state, and error-status handling into one test suite.

## Risks
The expected strings are highly sensitive to spacing, rounding, digit minimization, NaN/Inf spelling, signed zero, and platform floating representation. Large exact decimal constants make regressions obvious but also make intentional format-policy changes expensive to update.

## Test/build signals
Passing tests provide strong evidence that internal numerical I/O conforms to the expected runtime policy. Failures are useful because each table row reports the format, value, expected string or raw bits, and actual result.
