# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/robust_against_adl.cpp

## Purpose
Implements a clang-tidy check detecting unqualified calls that require ADL where libc++ policy forbids it.

## Important APIs/Data Structures
robust_against_adl_check constructor, registerMatchers, check, local matchers requiresADL, isOperator, isCustomizationPoint, isStatic.

## Control Flow
The matcher finds non-operator call expressions containing unresolved lookup that requires ADL, excludes known customization points and static member calls, and diagnoses ADL lookup.

## Dependencies
Depends on clang-tidy APIs, AST matchers, <algorithm>, C++20 ranges/array, and robust_against_adl.hpp.

## Integration Points
Registered as libcpp-robust-against-adl; supports libc++ coding-guideline enforcement.

## Risks
Allowlisted customization points are policy-sensitive. Template-dependent lookup can be hard to classify and may create false positives.

## Test/Build Signals
Clang-tidy diagnostics on test fixtures are the signal.
