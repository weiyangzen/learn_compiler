# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/ExpandMacroTests.cpp

## Purpose
This file tests the `ExpandMacro` tweak, which replaces a macro invocation with its expanded source text.

## Important APIs/data structures
It uses `TWEAK_TEST(ExpandMacro)`, `EXPECT_AVAILABLE`, `EXPECT_UNAVAILABLE`, and `apply` from `TweakTesting`. The test snippets cover object-like macros, function-like macros, nested expansion, and non-macro selections.

## Control flow
The test declares macro snippets, checks availability on macro references, checks unavailability away from macro references, and compares exact expanded source text after applying the tweak.

## Dependencies
It depends on `TweakTesting.h`, gtest/gmock, and Clang preprocessor expansion information through the tweak implementation.

## Integration points
The tweak exposes preprocessor expansion as an editor action, integrating token selection with macro expansion ranges and replacement text.

## Risks
Macro expansion text is sensitive to spelling locations, whitespace, arguments, nested macros, and whether the selected token is actually a macro use. Incorrect replacements can produce invalid code or expand the wrong range.

## Test/build signals
Passing indicates macro selections are recognized and expanded to the expected replacement text while non-macro selections remain unavailable.
