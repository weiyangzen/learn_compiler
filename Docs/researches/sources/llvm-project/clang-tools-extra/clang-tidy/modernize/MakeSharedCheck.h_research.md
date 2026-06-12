# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MakeSharedCheck.h

## Purpose
Declares the `modernize-make-shared` check as a specialization of `MakeSmartPtrCheck`.

## Important APIs/data structures
`MakeSharedCheck` derives from `MakeSmartPtrCheck`, declares a constructor, and overrides `getSmartPointerTypeMatcher`.

## Control flow
The base class handles matcher registration, diagnostics, fixes, include insertion, and option storage. This subclass contributes only `std::shared_ptr` type recognition.

## Dependencies
Depends on `MakeSmartPtrCheck.h`.

## Integration points
Registered by the modernize module. It inherits base options such as `MakeSmartPtrFunction`, `MakeSmartPtrFunctionHeader`, `IgnoreMacros`, and `IgnoreDefaultInitialization`.

## Risks
Any behavior change in the base class affects this check directly.

## Test/build signals
Build validates the pure virtual matcher override. Tests should include both default `std::make_shared` and custom make-function options.
