# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/OptionalValueConversionCheck.h

## Purpose
Declares the C++17 check for optional value extraction followed by optional reconstruction.

## Important APIs/Data Structures
Declares `OptionalValueConversionCheck` as a `ClangTidyCheck` subclass with constructor wiring through `StringRef Name` and `ClangTidyContext *Context`. It exposes the matcher/check callbacks needed by the clang-tidy framework. It declares `getCheckTraversalKind`, option storage, matcher registration, and check callbacks. Private state: vectors of configured optional type names and value method names.

## Control Flow
The header contributes no executable control flow; it defines the callback surface that the `.cpp` file fills in. `isLanguageVersionSupported` requires C++17 or later.

## Dependencies
Depends on `../ClangTidyCheck.h` for the base class, diagnostic API, option storage types, and matcher callback signatures. Other dependencies are intentionally kept in the implementation file unless state types require them in the declaration.

## Integration Points
Included by the sibling implementation and by the bugprone module registration layer. The class name is the stable integration contract used when the check is registered and instantiated.

## Risks
Signature drift between this declaration and the implementation will break the build. Any option member declared here also creates a persistence obligation in `storeOptions` and a behavior obligation in matcher/check code.

## Test/Build Signals
Header-level validation is mostly compile-time: the class must remain ABI-compatible with clang-tidy registration, override signatures must match `ClangTidyCheck`, and any private option fields must stay synchronized with implementation-side `Options.get` and `Options.store` usage.
