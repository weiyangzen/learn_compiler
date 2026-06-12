# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-semicolon-constexpr.cpp

## Purpose
This C++17 fixture tests `bugprone-suspicious-semicolon` around `if constexpr`. It ensures empty bodies after conditions are still detected where control flow is suspicious.

## Important APIs/Data Structures
The file defines `fail`, function templates `foo` and `foo2`, and `main` instantiations. Template parameter `X` controls `if constexpr` branches.

## Control Flow
The test places semicolons after conditional statements and uses following indented statements to determine suspicious empty bodies. Template instantiation checks constexpr-specific behavior.

## Dependencies
The RUN line invokes `%check_clang_tidy -std=c++17-or-later`.

## Integration Points
It integrates the checker with C++17 `if constexpr`, templates, branch parsing, and source indentation heuristics.

## Risks
The checker can mis-handle discarded `if constexpr` branches or warn inconsistently before and after template instantiation.

## Test/Build Signals
Passing means suspicious semicolons in constexpr-aware conditionals are diagnosed with stable line locations.
