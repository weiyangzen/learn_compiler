# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UniquePtrArrayMismatchCheck.h

## Purpose
Declares the `std::unique_ptr` specialization of the smart pointer array mismatch check.

## Important APIs/data structures
Inherits from `SmartPtrArrayMismatchCheck` and overrides the protected `getSmartPointerClassMatcher()` hook.

## Control flow
The base class owns the main matching and diagnostic lifecycle; this class supplies the unique_ptr class-template shape.

## Dependencies
Depends on `SmartPtrArrayMismatchCheck.h`.

## Integration points
The `.cpp` provides the unique_ptr matcher used by the generic base check.

## Risks
Changes to the base hook type or binding names must be mirrored here; the header itself has no options.

## Test/build signals
Build validation depends on the base class interface and the implementation override.

## Additional scope note
This header is an adapter boundary: it promises the base class a unique_ptr-specific matcher but leaves allocation-expression detection, diagnostics, and common smart-pointer behavior to `SmartPtrArrayMismatchCheck`.
