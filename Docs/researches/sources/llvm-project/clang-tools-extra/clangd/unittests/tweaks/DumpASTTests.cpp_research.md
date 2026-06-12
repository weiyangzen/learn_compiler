# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/DumpASTTests.cpp

## Purpose
This file tests the `DumpAST` debug tweak, which returns a textual dump of the AST node at the selected source location.

## Important APIs/data structures
It uses `TWEAK_TEST(DumpAST)`, `EXPECT_AVAILABLE`, `EXPECT_UNAVAILABLE`, and `apply`, with gMock matchers `StartsWith`, `HasSubstr`, and `AllOf` to inspect the returned message.

## Control flow
The test checks that selections on tokens inside code are available, comments are unavailable, and applying at a binary `+` expression returns a diagnostic-style message containing `BinaryOperator`, the operator spelling, and child `IntegerLiteral` nodes with expected columns.

## Dependencies
It depends on `TweakTesting.h`, gtest, and gmock.

## Integration points
The tweak is a developer-facing debugging hook into clang AST selection. It validates that clangd can map a cursor location to an AST node and return Clang's dump text through the tweak result channel.

## Risks
AST dump strings and source column formatting can change with Clang internals. Selection behavior must avoid comments and non-AST source regions.

## Test/build signals
Passing indicates the tweak is available on AST-backed code selections and returns a message containing the expected AST structure.
