# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UncheckedStringToNumberConversionCheck.cpp

## Purpose
Implements warnings for C string-to-number APIs that do not report conversion errors, including `atoi`-family calls and formatted input conversions.

## Important APIs/data structures
Defines `ConversionKind`, classifiers for conversion functions, scanf format strings, replacement function names, and conversion-type diagnostic wording.

## Control flow
The matcher binds converter and formatted-input functions. `check()` classifies direct converters immediately, extracts literal format strings for scanf variants, parses the first relevant conversion specifier, and diagnoses with a safer `strto*` replacement.

## Dependencies
Uses AST matchers, `clang/AST/FormatString` scanf parsing, target and language options, and `llvm::StringSwitch`.

## Integration points
The CERT module registers this implementation under `cert-err34-c`; native bugprone registration is outside the listed subset.

## Risks
Only literal format strings are analyzed, only the first problematic scanf conversion is reported, and argument index handling is specialized to scanf/fscanf/sscanf families.

## Test/build signals
Tests should cover `atoi`, `atof`, all scanf variants, length modifiers, unsigned and floating conversions, nonliteral formats, and C99/C++ language gating.
