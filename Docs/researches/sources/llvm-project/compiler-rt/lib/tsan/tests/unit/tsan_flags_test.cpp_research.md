# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_flags_test.cpp

## Purpose
This file tests TSan flag defaulting and option parsing from default options, environment options, and precedence rules.

## Important APIs/data structures
It uses `Flags`, `InitializeFlags`, test default option hook state, option strings `options1`/`options2`, and helper validators `VerifyOptions1` and `VerifyOptions2`.

## Control flow
Tests check basic initialization, defaults, parsing a default-options string, parsing environment options, and priority between option sources. Validators assert that each parsed flag matches expected values.

## Dependencies
It depends on `tsan_flags.h`, `tsan_rtl.h`, gtest, and C++ string support.

## Integration points
Runtime initialization consumes the same flag parser. Reporting and synchronization behavior depends on flags such as report toggles, suppressions, history, and halt behavior.

## Risks
Flag additions require updating defaults and parsing tests. Precedence tests can fail if environment/default-option ordering changes intentionally.

## Test/build signals
Passing flags unit tests indicates the runtime sees stable default and parsed flag values.
