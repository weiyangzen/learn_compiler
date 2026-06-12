# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/magic-numbers-bitfields.cpp

## Purpose
Tests `readability-magic-numbers` on bit-field widths while configuring several integer values as ignored.

## Important APIs/Data Structures
Defines small structs with bit-field members. The important data is the integer width expression attached to each field declaration.

## Control Flow
The check runs with ignored integer values `1;2;10;100;`. Widths matching ignored values should be silent, while width `3` is expected to warn as a magic number.

## Dependencies
Depends only on clang-tidy, FileCheck, and C++ bit-field parsing. No headers are included.

## Integration Points
Covers the check's AST handling for field declarations, complementing expression and initializer magic-number tests.

## Risks
Bit-field widths can be treated as type layout metadata rather than ordinary expressions. Missing coverage could either over-report common layout constants or miss non-ignored widths.

## Test/Build Signals
Passing requires exactly the configured magic-number warning for `3` and no warnings for ignored widths.
