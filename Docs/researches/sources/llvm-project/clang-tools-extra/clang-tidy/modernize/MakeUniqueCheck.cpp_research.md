# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MakeUniqueCheck.cpp

## Purpose
Implements the `modernize-make-unique` specialization of the smart-pointer modernization framework.

## Important APIs/data structures
The constructor passes `"std::make_unique"` to the base and computes `RequireCPlusPlus14` based on whether a custom make function is configured. `getSmartPointerTypeMatcher` matches `std::unique_ptr<T, std::default_delete<T>>` and binds `T` as `PointerType`.

## Control flow
The base class handles all pattern matching and fix generation. This subclass supplies type recognition and overrides language support: default `std::make_unique` requires C++14, while a configured custom make function can run in C++11.

## Dependencies
Depends on `MakeUniqueCheck.h`, AST matchers, and `MakeSmartPtrCheck`.

## Integration points
Integrated through the modernize module and base smart-pointer options. The deleter matcher intentionally restricts to the default deleter matching the pointee type.

## Risks
Non-default deleters are excluded because `make_unique` cannot preserve them. Array and initialization behavior is inherited from the base and must remain compatible with `unique_ptr`.

## Test/build signals
Tests should cover C++14 gating, C++11 with custom make function, default deleter matching, non-default deleter rejection, arrays, construction, reset, and inherited no-fix cases.
