# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UniquePtrArrayMismatchCheck.cpp

## Purpose
Specializes the shared smart-pointer array mismatch framework for `std::unique_ptr`.

## Important APIs/data structures
Implements the constructor and `getSmartPointerClassMatcher()` inherited from `SmartPtrArrayMismatchCheck`.

## Control flow
Construction passes the smart pointer kind string `unique` to the base. The matcher binds the pointee type from `std::unique_ptr<T, D>` and requires the deleter to be `std::default_delete<T>`, enabling the base class to compare it against array allocations.

## Dependencies
Uses AST matchers and the base class API from `SmartPtrArrayMismatchCheck.h`.

## Integration points
Implements `UniquePtrArrayMismatchCheck.h`; module registration and the generic mismatch algorithm are outside this listed subset.

## Risks
Only default deleter specializations matching the pointee type are considered; custom deleters are left to base behavior or intentionally ignored.

## Test/build signals
Tests should cover `unique_ptr<T>` initialized from `new T[]`, correct `unique_ptr<T[]>`, custom deleters, aliases, and default_delete matching.
