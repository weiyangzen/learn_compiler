# Research: sources/llvm-project/clang-tools-extra/clangd/ExpectedTypes.cpp

## Purpose
Implements simplified type equivalence and USR-based encoding for completion type matching.

## Important APIs and Data Structures
`toEquivClass()` maps clang `QualType`s to representative types: booleans to `BoolTy`, integers to `IntTy`, floats to `FloatTy`, arrays to pointers, references removed, qualifiers mostly dropped. `typeOfCompletion()` extracts value or function-return types from completion results. `OpaqueType::encode()` uses `index::generateUSRForType()`.

## Control Flow
`fromCompletionResult()` unwraps templates to templated declarations, extracts a `ValueDecl` type or function return type, and encodes it. `fromType()` directly encodes the provided type. Unsupported, dependent, null, or USR-generation-failing types produce `std::nullopt`.

## Dependencies
Uses clang AST context/type APIs, template declarations, code-completion consumer data, and unified symbol resolution USR generation.

## Integration Points
Used by completion scoring to determine contextual type matches without requiring the candidate's original AST.

## Risks
The model deliberately collapses many types and ignores some qualifiers, especially pointer pointee qualifiers. Function completions always match on return type, which may be undesirable for some syntactic contexts.

## Test and Build Signals
Tests should assert equivalence classes, array decay, function-return extraction, template unwrapping, and nullopt behavior for dependent/non-value completions.
