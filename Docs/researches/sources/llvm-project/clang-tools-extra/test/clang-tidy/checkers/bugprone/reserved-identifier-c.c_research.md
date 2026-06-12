# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/reserved-identifier-c.c

## Purpose
This C-mode test checks the C-specific reserved-identifier rules in `bugprone-reserved-identifier`.

## Important APIs and Data Structures
The important declarations are functions with double underscores in different positions: `foo__`, `f__o__o`, `f_________oo`, and `__foo`.

## Control Flow
The test confirms that double underscores are not automatically forbidden in C unless they appear at the beginning. Only `__foo` should warn and be fixed to `foo`.

## Dependencies
It depends on C language mode and clang-tidy's identifier classification logic.

## Integration Points
It integrates language-specific reserved-name rules with function declaration fix-its.

## Risks
Risks include applying C++ double-underscore rules in C mode or failing to generate the simple leading-underscore removal fix.

## Test/Build Signals
Signals are exactly one warning on `__foo` and a fix changing the declaration to `void foo(void);`.
