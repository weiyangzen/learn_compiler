# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/RawStringLiteralCheck.h

## Purpose
Declares the raw string literal modernization check.

## Important APIs/Data Structures
Defines `CharsBitSet` as `std::bitset<1 << CHAR_BIT>`. `RawStringLiteralCheck` stores `DelimiterStem`, `DisallowedChars`, and `ReplaceShorterLiterals`.

## Control Flow
The class supports C++11 and later, stores options, registers matchers, and handles matches in `check`.

## Dependencies
Includes `../ClangTidyCheck.h` and `<bitset>`.

## Integration Points
Instantiated by the modernize module for `modernize-raw-string-literal`. The class comment points at user-facing clang-tidy documentation.

## Risks
The public declaration exposes only high-level callbacks; constructor initialization must keep the bitset and options in a valid state before matching begins.

## Test/Build Signals
Build verifies override signatures and the availability of `CHAR_BIT`. Config serialization tests should validate both declared options.
