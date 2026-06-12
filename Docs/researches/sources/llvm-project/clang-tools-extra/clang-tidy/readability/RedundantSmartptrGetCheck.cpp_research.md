# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantSmartptrGetCheck.cpp

## Purpose
Implements removal of redundant `.get()` or `->get()` calls on smart-pointer-like objects in contexts where direct smart pointer operations are clearer.

## Important APIs/Data Structures
Helpers include `callToGet`, `knownSmartptr`, `registerMatchersForGetArrowStart`, `registerMatchersForGetEquals`, and `allReturnTypesMatch`. It supports standard `std::unique_ptr`/`std::shared_ptr` plus duck-typed classes with compatible `operator->`, `operator*`, and `get` return types.

## Control Flow
`registerMatchers` installs patterns for `ptr.get()->`, `*ptr.get()`, `!ptr.get()`, boolean conditions, ternary conditions, dependent member calls, and comparisons with null for known smart pointers. `check` verifies duck-typed return compatibility, skips configured macros, handles pointer-to-pointer/member cases conservatively, extends dependent call ranges to include parens, gets source text for the smart pointer expression, and replaces the get call with `ptr`, `*ptr`, or equivalent text.

## Dependencies
Uses AST matchers, lexer source text and token-end helpers, type binding, and clang diagnostic fix-its.

## Integration Points
Registered as `readability-redundant-smartptr-get`; header exposes C++ gate and `IgnoreMacros`.

## Risks
Source-text replacement can be sensitive to complex expressions and `->` endings. Duck typing requires post-match type equality because matcher type nodes may differ after desugaring. Pointer-to-pointer member access is skipped to avoid changing semantics.

## Test/Build Signals
Tests should include standard smart pointers, custom smart-pointer-like types, dependent calls, null comparisons, boolean contexts, pointer-to-pointer cases, macros, and return-type mismatch rejection.
