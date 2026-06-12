# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/MemberwiseConstructorTests.cpp

## Purpose
Tests clangd's `MemberwiseConstructor` tweak, which generates constructors from class fields.

## Important APIs/data structures
Uses `TWEAK_TEST(MemberwiseConstructor)`, availability macros, `apply`, gtest/gmock matchers (`Eq`, `HasSubstr`, `AllOf`, `Not`), and helper strings modeling move-only, copy-only, immovable, alias, pointer, reference, and template field types.

## Control flow
The suite separates availability, concrete edit output, and field-treatment behavior. Field-treatment builds parameterized snippets and checks whether generated constructors move, copy by value, copy by const reference, or reject the class.

## Dependencies
Depends on `TweakTesting.h`, gtest/gmock, clang type traits exposed through AST semantic analysis, and the tweak registry.

## Integration points
Verifies the tweak's integration with clang semantic properties for constructors, copy/move viability, default member initializers, anonymous members, unions, incomplete types, and templates.

## Risks
Small semantic-analysis changes can flip generated parameter passing style. Formatting and initializer-list spacing are exact-string tested, so edit rendering changes can fail tests even when behavior remains valid.

## Test/build signals
Passes when `MemberwiseConstructorTest` gtests accept the expected availability and generated constructor text.
