# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-char-misuse-c23.c

## Purpose
This C23 test validates `bugprone-signed-char-misuse` in C mode with fixed-underlying-type enum syntax available.

## Important APIs and Data Structures
Important constructs include signed-char-to-int conversions, assignments, pointer dereferences, signed/unsigned char comparisons, non-ASCII constants, and enums with fixed signed or unsigned char underlying types.

## Control Flow
The positive section warns on direct signed-char widening and signed/unsigned char comparisons. The ignored section proves enum declarations with fixed char underlying types, unsigned-char conversions, positive constants, descendant expressions, bool conversions, char-to-char conversions, and ASCII comparisons are accepted.

## Dependencies
It depends on C23-or-later parsing and the checker's signed-char conversion/comparison rules.

## Integration Points
It integrates signed-char diagnostics with newer C enum syntax.

## Risks
Risks include confusing enum underlying-type declarations with misuse, or warning on ASCII-safe comparisons that the checker intentionally ignores.

## Test/Build Signals
Signals are expected conversion/comparison warnings in the first section and no diagnostics in the ignored cases.
