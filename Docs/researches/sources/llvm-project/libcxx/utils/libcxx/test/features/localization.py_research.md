# Research: sources/llvm-project/libcxx/utils/libcxx/test/features/localization.py

## Purpose
This module detects host or target locale support and exposes locale-specific lit features and substitutions.

## Important APIs and Data Structures
It exports `features`. `_locales` maps canonical locale names used by tests to platform-specific alternatives. `_provide_locale_conversions` lists localeconv members that should be surfaced as substitutions. `_getLocaleFlagsAction()` creates `AddSubstitution` actions such as `%{LOCALE_CONV_FR_FR_UTF_8_THOUSANDS_SEP}`.

## Control Flow
The static `glibc-old-ru_RU-decimal-point` feature runs a small locale program. For each configured locale, a `Feature` calls `hasAnyLocale()` over alternative names. If the locale needs conversion substitutions and wide characters are enabled, `_getLocaleFlagsAction()` runs a program that selects the first supported locale, prints requested `localeconv()` members in escaped wide-string-friendly form, and returns substitution actions.

## Dependencies
It imports `compilerMacros`, `Feature`, `programSucceeds`, `hasAnyLocale`, `programOutput`, and `AddSubstitution` from the DSL plus Python `re`. It depends on target execution through `%{exec}` for locale probes.

## Integration Points
Localization tests use `locale.<name>` features and locale conversion substitutions to avoid hardcoding platform-specific locale spellings and separators.

## Risks
Locale availability is environment-dependent and may differ between build host and target. Conversion substitutions require wide-character support. The probe assumes locale names are ASCII-safe and that `localeconv()` values can be converted with `mbstowcs()`.

## Test/Build Signals
Lit feature lists should include only locales actually supported by the executor. Tests using locale conversion substitutions should compile with the generated wide string literals and not carry platform-specific expected text.
