# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-default-cxx98.cpp

## Purpose
This negative compatibility test ensures `modernize-use-equals-default` does not introduce C++11-only `= default` syntax when run in C++98 mode.

## Important APIs/Data Structures
The sole fixture `S` has an empty default constructor and destructor that would be candidates in newer standards.

## Control Flow
`%check_clang_tidy -std=c++98` runs the check. There are no expected diagnostics, and `CHECK-FIXES` confirms the original empty bodies remain intact.

## Dependencies
It depends on the clang-tidy test harness and C++98 parsing. No external declarations are used.

## Integration Points
The file validates the check's language-version gate before emitting modern C++ syntax.

## Risks
The regression risk is producing invalid C++98 code or emitting misleading modernization diagnostics in a mode that cannot accept the replacement.

## Test/Build Signals
A pass means the constructor and destructor are not changed to `= default` and the C++98 run remains clean.
