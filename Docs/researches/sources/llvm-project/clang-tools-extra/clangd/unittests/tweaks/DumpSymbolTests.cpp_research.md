# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/DumpSymbolTests.cpp

## Purpose
This file tests the `DumpSymbol` debug tweak, which returns serialized symbol information for the symbol under the cursor.

## Important APIs/data structures
It uses `TWEAK_TEST(DumpSymbol)`, `apply`, and gMock `StartsWith`/`HasSubstr`. The expected output contains JSON-like symbol fields including a stable symbol ID and USR for `void foo();`.

## Control flow
The test applies the tweak at `f^oo` in a function declaration and checks that the result starts with `message:` and includes the expected `"id"` and `"usr"` substrings.

## Dependencies
It depends on `TweakTesting.h`, gtest, gmock, and clangd symbol serialization from the tweak implementation.

## Integration points
`DumpSymbol` bridges cursor selection and clangd symbol-index/debug serialization, helping developers inspect symbol identity and USR generation.

## Risks
Symbol ID or USR generation changes will update expected strings. The test is intentionally narrow but sensitive to serialization format and symbol identity stability.

## Test/build signals
Passing indicates the tweak can locate a function symbol and emit expected debug metadata.
