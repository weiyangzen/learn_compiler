# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/ExtractVariableTests.cpp

## Purpose
Exercises the clangd `ExtractVariable` tweak across C++, C, and Objective-C snippets. The suite validates both selection availability and concrete rewrite output for introducing local variables from expressions.

## Important APIs/data structures
Uses `TWEAK_TEST(ExtractVariable)`, `EXPECT_AVAILABLE`, `EXPECT_UNAVAILABLE`, `apply`, `ExtraArgs`, and `Context` from `TweakTesting.h`. Test cases are large annotated strings and input/output pairs.

## Control flow
The single gtest body first checks many annotated availability regions, then switches language flags for C and Objective-C coverage, then iterates over rewrite pairs and compares `apply(input)` against expected code.

## Dependencies
Depends on the clangd tweak test harness, LLVM annotations, gtest, and language mode flags such as `-xc`, `-xobjective-c`, and `-std=c++20`.

## Integration points
Connects directly to the tweak registry by ID and indirectly to selection tree construction, AST building, and replacement application through `TweakTest`.

## Risks
Selection-sensitive cases are broad and fragile: changes in AST selection, formatting, statement insertion points, C designators, lambda/temporary handling, or Objective-C syntax can alter expected output.

## Test/build signals
Built as part of clangd unit tests. Strong signals are gtest pass/fail, especially exact string equality for generated edits and unavailable cases marked `/*error-ok*/`.
