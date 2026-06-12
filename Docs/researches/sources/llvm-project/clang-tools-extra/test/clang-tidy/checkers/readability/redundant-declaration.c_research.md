# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-declaration.c

## Purpose
C-language coverage for `readability-redundant-declaration`, checking duplicate extern variables, arrays, and function declarations before definitions.

## Important APIs/Data Structures
Uses C declarations for variables, arrays, and functions. The important structure is clang's redeclaration chain in C mode.

## Control Flow
Each redundant declaration is followed by a definition or later declaration that makes the earlier one unnecessary. The file expects warnings and comments/removals in fixes.

## Dependencies
Depends on C parsing through the `.c` extension and clang-tidy's redeclaration analysis.

## Integration Points
Provides pure C coverage for a check also exercised heavily in C++ mode.

## Risks
C declaration rules differ from C++, especially around tentative definitions and arrays. Incorrect fixes can remove declarations that are still needed for linkage or type information.

## Test/Build Signals
Passing requires expected diagnostics and fix lines for all C redundant declarations in the file.
