# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/ShowSelectionTreeTests.cpp

## Purpose
Tests the diagnostic/debug `ShowSelectionTree` tweak, which displays clangd's computed selection tree.

## Important APIs/data structures
Uses `TWEAK_TEST(ShowSelectionTree)`, availability macros, `apply`, and expected `"message:\n..."` output containing tree node descriptions.

## Control flow
The test first checks broad availability over code and comments, then applies the tweak to expression and statement selections and compares the emitted message text.

## Dependencies
Depends on clangd `SelectionTree`, annotations, gtest/gmock, and the tweak effect path for `ShowMessage`.

## Integration points
Validates that selection tree construction is reachable through normal tweak preparation and that message-only tweak effects are surfaced by `TweakTest::apply`.

## Risks
Any change in selection tree printing, AST node names, or selection range interpretation can break exact expected messages.

## Test/build signals
Gtest success indicates the debug tweak remains available and the printed selection tree shape is stable.
