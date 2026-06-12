# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-char-misuse-funsigned-char.cpp

## Purpose
This C++ test checks `bugprone-signed-char-misuse` under `-funsigned-char`.

## Important APIs and Data Structures
The file contains an explicit `signed char` conversion that must still warn and a plain `char` conversion that should not warn when plain `char` is unsigned.

## Control Flow
Control flow is two simple functions: `SignedChar()` provides a required diagnostic for the test harness, while `PlainChar()` documents the no-warning behavior.

## Dependencies
It depends on the `-funsigned-char` compiler flag.

## Integration Points
It integrates target/compiler char signedness with checker behavior.

## Risks
Risks include either suppressing explicit `signed char` because plain char is unsigned, or warning on plain `char` despite the flag.

## Test/Build Signals
Signals are one warning in `SignedChar()` and no warning in `PlainChar()`.
