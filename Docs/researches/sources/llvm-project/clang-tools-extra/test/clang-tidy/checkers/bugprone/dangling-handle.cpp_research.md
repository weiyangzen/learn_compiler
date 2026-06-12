# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/dangling-handle.cpp

## Purpose
This test verifies `bugprone-dangling-handle` for handle-like types, especially `std::basic_string_view` and `llvm::StringRef`, that can outlive temporaries or local storage.

## Important APIs/Data Structures
The file includes standard containers and strings, defines a minimal `llvm::StringRef`, declares `ReturnsAString`, and uses `std::string_view` variables, return statements, vector/set/map operations, and function calls.

## Control Flow
Positive cases bind handles to temporaries, by-value parameters, local arrays, local strings, and container insertions of temporaries. Negative cases return statics, string literals, pointers, references, lambda-bound references, and pass temporaries to non-storing functions.

## Dependencies
The test depends on standard headers and `%check_clang_tidy`. It runs separately for C++11/C++14 and C++17-or-later because `std::string_view` spelling and locations differ.

## Integration Points
It exercises handle-class configuration, temporary lifetime analysis, return-statement analysis, container method modeling, conditional operators, and version-dependent diagnostic locations.

## Risks
Lifetime analysis around lambdas and conditional expressions is conservative; the file documents a FIXME for a missed lambda-local return. C++ version differences can shift expected columns.

## Test/Build Signals
Two `RUN` lines invoke the checker with `HandleClasses: 'std::basic_string_view; ::llvm::StringRef;'` and check suffixes `CXX14` and `CXX17`.
