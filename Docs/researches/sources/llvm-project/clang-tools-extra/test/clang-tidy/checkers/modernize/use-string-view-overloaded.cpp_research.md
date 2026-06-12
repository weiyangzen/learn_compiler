# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-string-view-overloaded.cpp

## Purpose
This test covers `modernize-use-string-view` behavior around overloaded functions and methods, including an option that enables checking overload sets.

## Important APIs/Data Structures
The source includes `<string>` and `<utility>`, then defines overloaded free functions, methods, nested classes, inline namespaces, namespace-level using declarations, and C++20 templated overloads.

## Control Flow
The test is run three ways: overloaded checking disabled, enabled in C++17, and enabled in C++20. Non-overloaded or redeclared functions can be converted in all modes; true overload sets are only diagnosed under `CheckOverloadedFunctions: true`. Some C++20-only template and using-declaration cases are guarded by `USE_CXX20`.

## Dependencies
It depends on `%check_clang_tidy`, C++17-or-later and C++20-or-later modes, and config suffixes `DONTCHECK`, `CHECK`, and `CHECK-CXX20`.

## Integration Points
This file tests name lookup, overload detection, namespace traversal, method lookup, and template-related handling in the string-view checker.

## Risks
Changing a return type in an overload set can affect ABI and overload resolution. The test guards the option-controlled nature of that risk and checks that inline namespaces and using declarations do not hide overloads.

## Test/Build Signals
The suffix-specific `CHECK-MESSAGES` and `CHECK-FIXES` lines distinguish disabled, enabled, and C++20 behavior. Unexpected warnings in `DONTCHECK` or missing C++20 warnings indicate option or lookup regressions.
