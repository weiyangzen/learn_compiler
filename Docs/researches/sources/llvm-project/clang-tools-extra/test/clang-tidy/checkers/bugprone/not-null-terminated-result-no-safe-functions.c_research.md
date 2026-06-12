# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-no-safe-functions.c

## Purpose
This focused C test confirms that `bugprone-not-null-terminated-result` can be configured not to prefer safe functions even when Annex K macros are present.

## Important APIs and Data Structures
The relevant APIs are `memcpy`, `strlen`, and `strcpy`. The relevant option is `bugprone-not-null-terminated-result.WantToUseSafeFunctions: false`.

## Control Flow
The single bad example copies exactly `strlen(src)` bytes into a 13-byte array. The expected fix grows the destination to 14 and rewrites to ordinary `strcpy` instead of `strcpy_s`.

## Dependencies
It depends on the C fixture header, Annex K macro definitions, and clang-tidy option parsing.

## Integration Points
It integrates user configuration with the checker's fix-it strategy, proving the option overrides macro-based safe-function availability.

## Risks
The risk is option-name drift or default behavior accidentally taking precedence over the explicit false setting.

## Test/Build Signals
Signals are one diagnostic and a `CHECK-FIXES` block that uses `strcpy(dest, src)` rather than an `_s` call.
