# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-char-misuse-fsigned-char.cpp

## Purpose
This C++ test checks that plain `char` is treated as signed under `-fsigned-char` for `bugprone-signed-char-misuse`.

## Important APIs and Data Structures
The important data is `char CCharacter = -5` assigned to an `int`.

## Control Flow
The single function widens plain `char` to `int`. With the compiler flag making `char` signed, the checker should issue the same warning as for `signed char`.

## Dependencies
It depends on the `-fsigned-char` flag in the RUN line and clang's target char signedness.

## Integration Points
It integrates compiler option-dependent type properties with the checker.

## Risks
Risks include checking only syntactic `signed char` and missing option-dependent plain-char signedness.

## Test/Build Signals
Signals are one expected signed-char-to-int warning on the plain `char` conversion.
