# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-enum-usage.cpp

## Purpose
This fixture tests `bugprone-suspicious-enum-usage` with `StrictMode: false`. It focuses on non-strict detection of enums used as bitmasks despite suspicious enumerator values.

## Important APIs/Data Structures
The test declares empty and populated enums, power-of-two-like enum values, anonymous enums, `Days`, and a `PR34400` namespace covering negative enumerator bitwise expressions.

## Control Flow
`trigger` performs bitwise operations expected to mark enum types as bitmask candidates. `dont_trigger` covers arithmetic, comparison, and acceptable enum uses that should not warn.

## Dependencies
The RUN line uses `%check_clang_tidy -std=c++17` and configures `StrictMode: false`.

## Integration Points
This file validates default/non-strict checker policy, bitwise-use recognition, enum value analysis, anonymous enum behavior, and a regression case for negative enum constants.

## Risks
The checker must avoid treating every enum participating in bitwise syntax as an invalid bitmask. Non-strict mode also needs to differ meaningfully from the strict fixture.

## Test/Build Signals
Passing means only the expected enum declarations and use-site notes appear under non-strict configuration.
