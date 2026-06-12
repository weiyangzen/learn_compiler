# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/shared-ptr-array-mismatch.cpp

## Purpose
This C++ test validates `bugprone-shared-ptr-array-mismatch`, which detects `std::shared_ptr<T>` initialized with `new T[n]` instead of `std::shared_ptr<T[]>`.

## Important APIs and Data Structures
Important APIs and structures are `std::shared_ptr`, scalar `new`, array `new`, template instantiations, member initializers, return statements, function arguments, and macros that create types or initializers.

## Control Flow
The test covers braced and parenthesized initialization, whitespace-sensitive template arguments, object types, multi-declarator statements, struct members, constructor initializer lists, temporary arguments, return values, templates, and macro expansions. Custom deleter cases are intentionally accepted.

## Dependencies
It depends on `<memory>` and C++ AST recognition of shared pointer template arguments and new-array expressions.

## Integration Points
It integrates the checker with fix-it rewriting of template argument lists in normal and macro-adjacent code.

## Risks
Risks include breaking formatting in template arguments, warning when a custom deleter intentionally handles arrays, or missing declarations hidden by macros.

## Test/Build Signals
Signals are warnings on array-new/non-array-shared-ptr mismatches and fixes changing `shared_ptr<T>` to `shared_ptr<T[]>` where source ranges are writable.
