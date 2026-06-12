# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-member-init-ignore-macros.cpp

## Purpose
Tests `readability-redundant-member-init` with `IgnoreMacros: true`, focusing on redundant constructor initializers around macro-expanded tokens.

## Important APIs/Data Structures
Defines simple struct `S`, macro helpers `BRACES`, `EMPTY`, `NUMBER`, and `NAME`, and several structs with constructor initializer lists.

## Control Flow
Macro-origin initializers should be ignored, while ordinary redundant member initializers still warn and get fixed. Comment placement around initializers is also verified.

## Dependencies
Depends on C++ constructor initializer parsing, macro location checks, and the check's `IgnoreMacros` option.

## Integration Points
Option-specific companion to the main redundant-member-init test, pinning macro suppression semantics.

## Risks
Constructor initializer lists are punctuation-sensitive. Removing macro-expanded tokens can corrupt the comma-separated list or delete comments.

## Test/Build Signals
Passing requires 4 warnings and 4 fix checks only for non-ignored cases.
