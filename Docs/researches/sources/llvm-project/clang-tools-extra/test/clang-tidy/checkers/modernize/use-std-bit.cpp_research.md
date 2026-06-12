# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-bit.cpp

## Purpose
This test validates `modernize-use-std-bit`, replacing common bit-manipulation idioms with C++20 `<bit>` functions.

## Important APIs/Data Structures
The file covers `std::has_single_bit`, `std::popcount`, `std::rotl`, and `std::rotr` candidates. It defines integer-like negative types, fake `std::bitset`, integer aliases, macro patterns, casts, promotion-sensitive returns, and invalid rotate patterns.

## Control Flow
The check runs twice in C++20-or-later mode: default behavior and `HonorIntPromotion: true`. `CHECK-FIXES` validates include insertion and suffix-specific fixes for promotion-sensitive rotate expressions.

## Dependencies
It depends on `<bit>` APIs, AST pattern matching for arithmetic/bitwise expressions, fake `std::bitset` declarations, integer promotion rules, and macro source tracking.

## Integration Points
The file integrates idiom recognition, type safety checks, include insertion, macro no-fix policy, and option-driven cast preservation.

## Risks
Bit idiom rewrites are semantically sensitive: signed types, overloaded operators, truncating bitsets, mixed operands, and integer promotions can change results.

## Test/Build Signals
Passing requires expected warnings and fixes for valid idioms, no fixes for macro-expanded expressions, no warnings for invalid patterns, and correct promotion suffix behavior.
