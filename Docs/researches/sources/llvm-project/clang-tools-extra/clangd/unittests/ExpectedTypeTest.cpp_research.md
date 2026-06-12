# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ExpectedTypeTest.cpp

## Purpose
This file tests conversion from Clang `QualType` and code-completion declarations into clangd's opaque expected-type representation. The behavior is used to compare completion candidates against contextual expected types without exposing full Clang type details.

## Important APIs/Data Structures
- `OpaqueType::fromType(ASTContext &, QualType)`: canonicalizes a type into an opaque comparable value.
- `OpaqueType::fromCompletionResult(ASTContext &, CodeCompletionResult)`: derives the candidate result type for completion ranking.
- `ExpectedTypeConversionTest`: GTest fixture that builds one `ParsedAST` per test and provides helpers for declaration lookup and equivalence-class construction.
- `ParsedAST`, `TestTU`, `ASTContext`, `NamedDecl`, `ValueDecl`, and `QualType`: Clang/clangd AST primitives used to obtain test types.
- `EquivClass`: local alias grouping declaration names whose opaque type should compare equal.

## Control Flow
The fixture builds inline code with `TestTU::withCode().build()`, looks up declarations by name, extracts canonical value types, converts them to `OpaqueType`, and groups matching raw opaque keys. `BasicTypes` checks broad equivalence classes: integer family, floating family, distinct pointer pointees, and user types. `ReferencesDontMatter` proves reference and cv-reference forms collapse to the underlying type. `ArraysDecay` checks arrays and array references are comparable to pointers. `FunctionReturns` checks completion results for function declarations use return types. `Templates` accepts non-dependent template function/variable result types but returns `std::nullopt` for dependent results.

## Dependencies
The file includes `ExpectedTypes.h`, `ParsedAST.h`, `TestTU.h`, Clang AST headers, LLVM `StringRef`, and GTest/GMock. It uses clangd's test AST builder and Clang code-completion result model, but it does not depend on the full completion pipeline.

## Integration Points
Opaque expected types are consumed by code completion ranking and filtering. These tests document which type distinctions matter for matching: references are ignored, arrays decay, numeric types are bucketed coarsely, and dependent template results are unavailable rather than guessed.

## Risks
Over-coarse equivalence can overboost irrelevant completions, while over-precise equivalence can miss useful candidates. Dependent template handling deliberately returns no type, so callers must tolerate `std::nullopt`. Changes in Clang canonical type behavior can alter raw opaque keys even when user-visible type intent is unchanged.

## Test/Build Signals
The `ExpectedTypeConversionTest.*` cases are clangd unit tests. Passing them confirms the expected type grouping and completion-result extraction contracts used by completion ranking.
