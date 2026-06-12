# Research: sources/llvm-project/libcxxabi/test/catch_pointer_reference.pass.cpp

## Purpose

This test validates ABI exception matching for pointer handlers and references to pointer handlers. It covers cv-qualified pointer combinations, derived-to-base pointer conversions, ambiguous bases, and private/protected inheritance exclusions.

## Important APIs and Data Structures

The hierarchy includes `Base`, `Derived`, `Derived2`, `Ambiguous`, `Private`, and `Protected`. Template helpers `assert_catches<T,E,O>` and `assert_cannot_catch<T,E,O>` throw a pointer produced from an object and assert whether a handler type catches or falls through.

## Control Flow

Functions `f1` through `f7` cover valid and invalid same-type, base, derived, and reference-to-pointer catches across all cv combinations. `f8` documents an ABI defect where reference-to-pointer handlers still catch derived-to-base cases. `f9` through `f13` verify ambiguous, private, and protected base conversions are rejected for both pointer and reference-to-pointer handlers. `main` runs all cases.

## Dependencies

The file depends on exception support, RTTI for pointer handler matching, access/ambiguity metadata in typeinfo, and compiler support for the cv-qualified template instantiations.

## Integration Points

It is a broad libcxxabi conformance test for the ABI 15.3 pointer handler rule. It ties compiler-emitted class hierarchy metadata to runtime `can_catch` decisions.

## Risks

The ABI caveat around `cv T* cv&` means the test encodes current ABI behavior rather than an ideal language-only model. Overlooking access or ambiguity checks would cause invalid base pointer catches.

## Test and Build Signals

Lit disables it under `no-exceptions`. Passing requires all thirteen functions to complete, with valid catches succeeding and invalid ambiguous/private/protected cases reaching catch-all.
