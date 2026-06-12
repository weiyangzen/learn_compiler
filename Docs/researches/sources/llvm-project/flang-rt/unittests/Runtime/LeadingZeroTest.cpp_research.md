# Research: sources/llvm-project/flang-rt/unittests/Runtime/LeadingZeroTest.cpp

## Purpose
This file tests Fortran 202X leading-zero control for formatted real output. It covers `LZ`, `LZP`, `LZS`, and the `LEADING_ZERO=` specifier exposed through the runtime I/O API.

## Important APIs/data structures
The helper `FormatReal` writes one `double` through `IONAME(BeginInternalFormattedOutput)`, `IONAME(OutputReal64)`, and `IONAME(EndIoStatement)`, then trims trailing blanks for comparison. `CompareFormattedStrings` pads expected strings to the produced width. Tests derive from `CrashHandlerFixture` through `LeadingZeroTests`.

## Control flow
Most tests enumerate a small table of format/value/expected-output cases, write the value into an internal output buffer, and assert exact text. Other tests create an I/O cookie manually to switch `LZP` and `LZS` in one format or to call `IONAME(SetLeadingZero)` before output.

## Dependencies
The test depends on `CrashHandlerFixture.h`, `flang/Runtime/io-api.h`, descriptor headers, gtest, and C string utilities. It relies on the runtime format parser recognizing comma-separated and non-comma forms such as `(LZPF6.1)`.

## Integration points
The file exercises the formatted-output path used by F, E, D, and G edit descriptors, including G's F-path and E-path selection. It verifies that external `LEADING_ZERO=` state is overridden by explicit edit descriptors.

## Risks
Exact spacing is significant, so width changes, trimming behavior, or altered processor-defined `LZ` policy will cause failures. Scale-factor handling is subtle because positive scale can make a zero before the decimal non-optional.

## Test/build signals
Passing tests indicate that optional leading-zero emission is consistent for positive, negative, zero, sub-unit, and greater-than-one values. Failures generally isolate to format parsing, leading-zero state propagation, or real edit descriptor rendering.
