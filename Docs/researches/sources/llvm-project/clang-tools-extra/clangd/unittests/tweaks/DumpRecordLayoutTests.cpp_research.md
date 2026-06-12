# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/DumpRecordLayoutTests.cpp

## Purpose
This file tests the `DumpRecordLayout` debug tweak, which reports Clang record layout information for complete record declarations.

## Important APIs/data structures
It uses `TWEAK_TEST(DumpRecordLayout)`, `EXPECT_AVAILABLE`, `EXPECT_UNAVAILABLE`, `apply`, and gMock message matchers. The semantic target is a complete non-template `struct`/record.

## Control flow
The test asserts availability on the record declaration tokens of a complete struct and unavailability on fields, forward declarations, class templates, and enums. Applying to `struct X { int x; int y; };` must produce a message containing a layout line for `int x`.

## Dependencies
It depends on `TweakTesting.h`, gtest, gmock, and Clang record-layout dumping through the tweak implementation.

## Integration points
The tweak exposes AST record-layout diagnostics through clangd, useful for debugging ABI/layout questions from editor code actions.

## Risks
Record-layout output is Clang-version-sensitive. The availability logic must reject unsupported incomplete, templated, or non-record selections to avoid misleading dumps.

## Test/build signals
Passing means layout dumping is exposed for complete records and rejects unsupported selections.
