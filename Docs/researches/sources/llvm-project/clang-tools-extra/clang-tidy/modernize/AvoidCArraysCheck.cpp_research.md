# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidCArraysCheck.cpp

## Purpose
Implements `modernize-avoid-c-arrays`, warning on C-style array type locations and recommending `std::array`, `std::vector`, or `std::span`.

## Important APIs/data structures
Defines helper `getAs` for `DynTypedNode` or direct casts and local matchers for valid `TypeLoc`, array types, extern C contexts, `main` argv parameters, and implicit template instantiations. The check stores `AllowStringArrays`.

## Control flow
Construction reads `AllowStringArrays`. `registerMatchers` optionally suppresses string-literal initialized character arrays, then registers `typeLoc` matches for array types excluding extern C, `main` parameters, and implicit template instantiations. It separately matches array types in template arguments. `check` chooses the matched `TypeLoc`, determines whether it is a parameter or VLA, builds recommendation text, and emits a diagnostic on the array source range.

## Dependencies
Depends on clang AST context, AST matchers, type locations, and LLVM `join`.

## Integration points
The header gates the check to C++11 and source-spelled traversal. Diagnostics are consumed by clang-tidy without fix-its.

## Risks
Template argument array type locations and implicit instantiations are easy to over-report. String-array suppression is intentionally narrow and only applies when configured.

## Test/build signals
Tests should include fixed arrays, VLAs, incomplete function parameters, C++20 span recommendation, extern C exclusions, `main` argv, string arrays with the option, and template argument locations.
