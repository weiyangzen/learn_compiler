# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/ObjCLocalizeStringLiteralTests.cpp

## Purpose
Validates the `ObjCLocalizeStringLiteral` tweak for wrapping Objective-C string literals in localized string calls.

## Important APIs/data structures
Uses `TWEAK_TEST(ObjCLocalizeStringLiteral)`, `ExtraArgs` to force Objective-C mode, availability macros, `apply`, and annotated source snippets around `@"..."` literals.

## Control flow
The test configures `-x objective-c`, checks availability inside Objective-C string literals and unavailability over larger invalid ranges or plain C strings, then compares one applied transformation to expected output.

## Dependencies
Depends on clang Objective-C parsing, clangd tweak preparation, gtest, and the shared `TweakTest` harness.

## Integration points
Confirms the tweak only activates on Objective-C string literals and produces the expected `NSLocalizedString`-style replacement through clangd edit plumbing.

## Risks
Literal token boundary handling is selection-sensitive. Objective-C parser or string literal AST changes can affect availability, and output is exact-string checked.

## Test/build signals
The gtest gives direct signals for language-mode gating, selection correctness, and final replacement text.
