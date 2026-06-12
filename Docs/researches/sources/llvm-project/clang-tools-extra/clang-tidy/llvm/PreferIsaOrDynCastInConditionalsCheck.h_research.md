# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/PreferIsaOrDynCastInConditionalsCheck.h

## Purpose
Declares the LLVM clang-tidy check that rewrites unsafe or unidiomatic casting calls in conditionals.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, gates to C++, and overrides matcher registration and match handling.

## Control Flow
The header establishes a pure matcher-based check lifecycle: register statement/expression matchers and process bound calls in `check()`.

## Dependencies
Depends on `../ClangTidyCheck.h` for base functionality and AST matcher signatures.

## Integration Points
Registered by `LLVMTidyModule.cpp` under the long `llvm-prefer-isa-or-dyn-cast-in-conditionals` name.

## Risks
The declaration is stable and has no private state. Behavior changes are localized to matcher logic in the implementation.

## Test/Build Signals
Build signal is successful module compilation. Tests should verify the C++ language gate and check registration.
