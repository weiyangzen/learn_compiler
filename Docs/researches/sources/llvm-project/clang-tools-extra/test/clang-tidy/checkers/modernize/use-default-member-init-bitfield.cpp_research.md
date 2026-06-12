# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-default-member-init-bitfield.cpp

## Purpose
This file tests C++20 bit-field support in `modernize-use-default-member-init`. It verifies that a constructor initializer for a bit-field can become a default member initializer.

## Important APIs/Data Structures
The fixture is `PositiveBitField`, containing a constructor initializer `i(6)` and a bit-field declaration `int i : 5`. The expected fix is `int i : 5{6};`.

## Control Flow
The checker runs in C++20-or-later mode because default member initializers for bit-fields are only valid in modern C++. The single positive case expects the constructor initializer to be removed and the bit-field declaration to receive a brace initializer.

## Dependencies
The source is self-contained and depends on language standard gating for bit-field default member initializers.

## Integration Points
It integrates the default-member-init checker with bit-field declaration rewriting and C++20 feature availability.

## Risks
Applying this rewrite in older standards would produce invalid C++. Bit-field declarations also have a different token layout from ordinary fields, so source insertion must occur after the width expression.

## Test/Build Signals
The `RUN` line is `%check_clang_tidy -std=c++20-or-later %s modernize-use-default-member-init %t`. Passing requires one warning and the exact bit-field fix.
