# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/magic-numbers.cpp

## Purpose
Main coverage file for `readability-magic-numbers`, testing integer, floating, unary, macro, assertion-helper, enum, constant, and ignored-value behavior.

## Important APIs/Data Structures
Uses configured `IgnoredIntegerValues`, `IgnoredFloatingPointValues`, and macro helpers like `INT_MACRO` and `ASSERTION_HELPER`. The source includes diverse literal contexts rather than external APIs.

## Control Flow
The file alternates between literals that should warn and literals that are allowed by defaults or configuration. Diagnostic comments verify literal spelling and source locations; there are no fix-its.

## Dependencies
Depends on clang-tidy configuration parsing, FileCheck, and clang literal classification for decimal, hex, floating, and macro-origin tokens.

## Integration Points
Acts as the baseline regression suite for the check's matcher and option behavior, with smaller companion files covering bit-fields, UDLs, and all-float ignoring.

## Risks
Magic-number checks are prone to noisy false positives. The key risks are mishandling negative literals, macro expansion sites, scientific/hex float spelling, and option matching.

## Test/Build Signals
A passing test reports 23 expected diagnostics and no fix verification because this check is diagnostic-only.
