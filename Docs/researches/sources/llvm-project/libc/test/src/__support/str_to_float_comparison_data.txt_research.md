# Research: sources/llvm-project/libc/test/src/__support/str_to_float_comparison_data.txt

## Purpose
Provides a small built-in parse-number comparison dataset for string-to-float and string-to-double conversion testing.

## Important APIs/Data Structures
The data format is text: 16-bit, 32-bit, and 64-bit IEEE-754 hexadecimal encodings followed by the decimal input string. This file includes representative normal, fractional, integer, and overflow-to-infinity cases.

## Control Flow
The companion comparison test can parse lines in this format, ignoring comments beginning with `#`. Each data line maps a decimal string to expected `float` and `double` raw bits.

## Dependencies
No code dependencies; it is data tied to `str_to_float_comparison_test.cpp` and the parse-number-fxx-test-data format described there.

## Integration Points
Acts as a repository-local sample for comparison testing without requiring the large external dataset.

## Risks
A small sample cannot cover full conversion accuracy. Format drift, lowercase hex, or different column widths would break the fast fixed-offset parser in the test.

## Test/Build Signals
The file itself is not compiled. Its signal is whether the comparison test can use equivalent lines to produce zero failures and zero one-bit differences.
