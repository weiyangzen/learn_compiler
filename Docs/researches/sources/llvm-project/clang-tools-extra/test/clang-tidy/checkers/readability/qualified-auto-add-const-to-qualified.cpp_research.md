# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/qualified-auto-add-const-to-qualified.cpp

## Purpose
Tests the `readability-qualified-auto.AddConstToQualified` option, especially whether fixes add `const` when qualifying `auto` pointer declarations.

## Important APIs/Data Structures
Uses a small function with `auto` variables initialized from pointer-returning expressions. It compares default behavior with `AddConstToQualified: false`.

## Control Flow
The default run expects `auto` to become a qualified spelling that includes constness when appropriate; the `NOCONST` run verifies the alternate fix output.

## Dependencies
Depends on clang-tidy option parsing and type deduction for `auto` pointer declarations.

## Integration Points
Narrow option-specific companion to the larger qualified-auto suite.

## Risks
Adding const in the wrong place can alter mutability of the pointer or pointee. The option must affect only the intended fix-it text.

## Test/Build Signals
Passing requires both default and `NOCONST` FileCheck suffixes to match their expected fixes.
