# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-scoped-lock.cpp

## Purpose
This comprehensive test validates `modernize-use-scoped-lock` rewrites from `std::lock_guard` to `std::scoped_lock`.

## Important APIs/Data Structures
The file uses `<mutex>`, `std::mutex`, `std::lock`, `std::lock_guard`, adopt-lock constructors, nested scopes, conditionals, loops, lambdas, templates, and templated mutex types.

## Control Flow
The check runs in C++17-or-later mode. Single lock guards are rewritten directly; multiple lock guards in the same scope produce a diagnostic suggesting a single `std::scoped_lock` with note diagnostics for additional locks.

## Dependencies
It depends on `<mutex>`, C++17 `std::scoped_lock`, Clang scope/declaration analysis, and FileCheck for both messages and fixes.

## Integration Points
The test covers lock declaration matching, adopt-lock argument reordering, scope grouping, lambda/template traversal, and multi-declaration note emission.

## Risks
Incorrect grouping can change lock acquisition timing or deadlock behavior. Rewriting adopt-lock constructors with the wrong argument order would be semantically wrong.

## Test/Build Signals
Passing requires exact single-lock fixes, expected multi-lock warnings and notes, and stable behavior in nested, templated, and lambda contexts.
