# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/AnnotateHighlightingsTests.cpp

## Purpose
This file tests the `AnnotateHighlightings` tweak, which annotates semantic highlighting tokens directly in source text for debugging.

## Important APIs/data structures
It uses `TWEAK_TEST(AnnotateHighlightings)`, `EXPECT_AVAILABLE`, and `apply` from `TweakTesting`. Expected output embeds comments containing token kind and modifier names such as `Function`, `Variable`, `decl`, `def`, `readonly`, `fileScope`, and `globalScope`.

## Control flow
The test asserts the tweak is broadly available, including over selected ranges. It applies the tweak to small snippets and checks exact comment insertion. One case verifies only the targeted range is annotated.

## Dependencies
It depends on clangd tweak testing infrastructure and gtest.

## Integration points
The tweak exposes clangd semantic-highlighting classification through source edits, making it a debugging aid for semantic tokens.

## Risks
Any change in semantic token kinds, modifier naming, selection range filtering, or insertion formatting will alter expected strings. The tweak must avoid annotating outside the requested selection.

## Test/build signals
Passing indicates semantic highlighting annotations are available and exact for function declarations/definitions, variable definitions, and selected ranges.
