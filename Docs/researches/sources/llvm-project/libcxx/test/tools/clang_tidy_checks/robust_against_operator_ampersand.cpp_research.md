# Research: sources/llvm-project/libcxx/test/tools/clang_tidy_checks/robust_against_operator_ampersand.cpp

## Purpose
Implements a clang-tidy check that replaces dependent unary operator& calls with std::addressof.

## Important APIs/Data Structures
robust_against_operator_ampersand constructor, registerMatchers, check, compatibility definition for dependentScopeDeclRefExpr on older Clang.

## Control Flow
Matcher binds type-dependent unary & operator calls excluding dependent scope references. check diagnoses and emits a FixIt replacing the expression with std::addressof(argument text).

## Dependencies
Depends on clang-tidy APIs, clang AST matchers, clang Tooling FixIt, robust_against_operator_ampersand.hpp, and Clang version macros.

## Integration Points
Registered as libcpp-robust-against-operator-ampersand and used to enforce address-taking policy for dependent user types.

## Risks
FixIt text generation can be fragile for complex source ranges. Compatibility shim should be removed when old Clang support is dropped.

## Test/Build Signals
Signals include clang-tidy diagnostics and fix-it output in tests.
