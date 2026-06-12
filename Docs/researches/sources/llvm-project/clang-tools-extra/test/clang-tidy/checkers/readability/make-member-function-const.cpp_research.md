# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/make-member-function-const.cpp

## Purpose
Tests `readability-make-member-function-const`, identifying member functions that do not mutate object state and can be marked `const`.

## Important APIs/Data Structures
Defines classes with fields, methods, references, pointers, static data, templates, overloads, macros, and helper macros such as `FUN`, `T`, and `T2`. The data structures model member access and const-correctness cases.

## Control Flow
Positive methods read fields, call const members, or return const-safe data and should get diagnostics/fixes. Negative methods mutate state, call non-const APIs, depend on macros, or otherwise cannot safely gain `const`.

## Dependencies
Uses the clang semantic model for member function qualifiers and source rewriting. No external headers are required.

## Integration Points
Connects AST const analysis with fix-it insertion after the member function declarator, verified through FileCheck.

## Risks
Incorrectly adding `const` can break overload resolution or reject valid mutations through aliases. Missing macro and template cases could produce uncompilable fixes.

## Test/Build Signals
Passing requires 17 diagnostics and 18 fix checks from the `%check_clang_tidy` run.
