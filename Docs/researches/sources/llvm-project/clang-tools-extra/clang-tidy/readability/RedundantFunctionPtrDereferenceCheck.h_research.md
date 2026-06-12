# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantFunctionPtrDereferenceCheck.h

## Purpose
Declares the check that eliminates redundant function pointer dereference syntax.

## Important APIs/Data Structures
`RedundantFunctionPtrDereferenceCheck` derives from `ClangTidyCheck`, has a trivial constructor, and overrides `registerMatchers` and `check`.

## Control Flow
The clang-tidy framework constructs the check, calls matcher registration, and dispatches matched unary operators to `check`.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by the corresponding `.cpp` and registered under `readability-redundant-function-ptr-dereference`.

## Risks
No explicit language gate is declared in the header, so behavior follows the base check's default support.

## Test/Build Signals
Compile coverage verifies framework hook signatures. Runtime tests should validate the precise function-pointer decay case.
