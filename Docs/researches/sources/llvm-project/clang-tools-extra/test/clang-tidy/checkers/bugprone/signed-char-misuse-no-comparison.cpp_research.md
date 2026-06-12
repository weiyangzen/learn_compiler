# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-char-misuse-no-comparison.cpp

## Purpose
This test verifies that `bugprone-signed-char-misuse` can disable signed/unsigned char comparison diagnostics while keeping conversion diagnostics.

## Important APIs and Data Structures
The relevant option is `DiagnoseSignedUnsignedCharComparisons: false`. The code contains a signed-char-to-int conversion and a signed/unsigned char equality comparison.

## Control Flow
The conversion should warn. The comparison should remain silent because the option disables that diagnostic family.

## Dependencies
It depends on clang-tidy option parsing and signed-char type recognition.

## Integration Points
It integrates checker subfeature configuration with diagnostic emission.

## Risks
Risks include the option disabling too much or being ignored for comparison expressions.

## Test/Build Signals
Signals are exactly one warning on the conversion and no warning on the comparison.
