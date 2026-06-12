# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MakeSharedCheck.cpp

## Purpose
Implements the `modernize-make-shared` specialization of the shared smart-pointer modernization framework.

## Important APIs/data structures
The constructor passes `"std::make_shared"` to `MakeSmartPtrCheck`. `getSmartPointerTypeMatcher` returns a matcher for `std::shared_ptr<T>` class template specializations and binds the single pointee template argument as `PointerType`.

## Control flow
All matching and replacement control flow lives in `MakeSmartPtrCheck`. This file supplies only the smart pointer type matcher used by the base class to detect construction and reset patterns.

## Dependencies
Depends on `MakeSharedCheck.h`, AST matchers, and the base smart-pointer check.

## Integration points
The base class consumes `PointerType` binding to ensure the `new` expression allocates the same type as the target `shared_ptr`.

## Risks
The matcher is specific to `::std::shared_ptr` with one template argument after desugaring. Aliases are handled through type desugaring, but custom shared-pointer types require the configurable base function only if a derived check supplies a matcher.

## Test/build signals
Tests should cover direct `std::shared_ptr<T>(new T(...))`, aliases, reset, no-fix unsafe initialization cases inherited from the base, and include insertion for `<memory>`.
