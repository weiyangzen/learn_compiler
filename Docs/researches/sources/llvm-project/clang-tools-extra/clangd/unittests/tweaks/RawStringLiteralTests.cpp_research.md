# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/RawStringLiteralTests.cpp

## Purpose
Tests `RawStringLiteral`, which converts escaped ordinary C++ string literals into raw string literals.

## Important APIs/data structures
Uses `TWEAK_TEST(RawStringLiteral)`, `Context = Expression` or `File`, `ExtraArgs`, availability macros, and `apply`.

## Control flow
The main test checks availability for escapable literals and unavailability for raw, macro, non-ASCII-prefixed, or unsupported escape cases, then validates one rewrite. Separate tests verify unavailability in C and C++98 modes.

## Dependencies
Depends on clang tokenization of string literal chunks, language standard flags, gtest/gmock, and `TweakTesting`.

## Integration points
Verifies the tweak's language-mode gating and its integration with expression-context wrapping and token-preserving edit output.

## Risks
Raw string delimiter generation, multi-token literal handling, escape classification, and language standard checks are likely regression points.

## Test/build signals
Passing tests confirm exact replacement text and correct refusal in unsupported C/C++98 modes.
