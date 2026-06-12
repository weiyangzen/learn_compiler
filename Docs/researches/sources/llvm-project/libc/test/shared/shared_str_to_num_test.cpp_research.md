# Research: sources/llvm-project/libc/test/shared/shared_str_to_num_test.cpp

## Purpose
Unit tests for shared string-to-integer and expanded-float conversion helpers.

## Important APIs/data structures
Uses `shared::strtointeger`, `shared::ExpandedFloat`, `binary_exp_to_float`, `decimal_exp_to_float`, and `shared::RoundDirection::Nearest`.

## Control flow
Integer tests parse decimal and auto-base hexadecimal strings. Float tests construct expanded binary/decimal representations of 1.25 and check mantissa, exponent, and error outputs.

## Dependencies
Depends on shared str-to-float and str-to-integer support plus unit-test assertions.

## Integration points
Validates shared conversion helpers used by libc parsing implementations.

## Risks
The examples are narrow and do not cover overflow, invalid input, or alternate rounding modes.

## Test/build signals
Passing requires expected parsed lengths, values, exponents/mantissas, and zero error codes.
