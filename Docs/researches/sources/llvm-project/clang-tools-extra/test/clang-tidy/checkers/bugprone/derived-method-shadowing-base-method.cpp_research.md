# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/derived-method-shadowing-base-method.cpp

## Purpose
This test covers `bugprone-derived-method-shadowing-base-method`, which warns when a derived method hides a base method with the same name rather than overriding or intentionally overloading it.

## Important APIs/Data Structures
`Base` defines ordinary and virtual methods. Derived classes test direct and indirect inheritance, inline definitions, final/override methods, static methods, templates, typedefs, multiple inheritance, and an ignored `std::thread::join`-like case.

## Control Flow
The file is declaration-driven. Out-of-class `A::method` verifies only declarations are checked, not repeated definitions.

## Dependencies
It is standalone C++ and uses `%check_clang_tidy`.

## Integration Points
It exercises base-method lookup across direct and indirect bases, signature comparison, override/final recognition, typedef-resolved parameter types, templates not yet handled, and library-like base exclusions.

## Risks
The checker must avoid warning on legitimate overrides while catching ambiguous same-name methods with different signatures. Template method support is explicitly incomplete in the fixture.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s bugprone-derived-method-shadowing-base-method %t`. Expected warnings include notes pointing to the base definition location.
