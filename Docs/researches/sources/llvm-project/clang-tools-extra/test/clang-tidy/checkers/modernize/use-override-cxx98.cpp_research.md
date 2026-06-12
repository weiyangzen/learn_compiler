# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override-cxx98.cpp

## Purpose
This compatibility test ensures `modernize-use-override` does not introduce C++11 `override` syntax in C++98 mode.

## Important APIs/Data Structures
`Base` and `SimpleCases` contain a virtual destructor and two virtual functions that would be candidates in newer standards.

## Control Flow
The check runs with `-std=c++98`. `CHECK-FIXES` confirms declarations remain unchanged.

## Dependencies
It depends on language-mode gating in the check and the clang-tidy test harness.

## Integration Points
The file tests the check's standard-version guard before emitting override annotations.

## Risks
Adding `override` in C++98 would produce uncompilable code and break projects intentionally checked in older modes.

## Test/Build Signals
Passing means no `override` replacements appear and the original declarations remain in the fix output.
