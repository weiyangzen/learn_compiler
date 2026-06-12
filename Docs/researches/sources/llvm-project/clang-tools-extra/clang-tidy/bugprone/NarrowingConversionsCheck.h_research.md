# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/NarrowingConversionsCheck.h

## Purpose
Declares the configurable check for narrowing conversions among builtin numeric types.

## Important APIs/Data Structures
Declares option storage, matcher/check callbacks, diagnostic helper methods, conversion-category handlers, conditional-operator handling, and equivalent-size suppression. Private fields store all seven configuration values.

## Control Flow
The header encodes the implementation's dispatch design: public callbacks feed private handlers classified by cast kind or binary assignment; diagnostic helpers centralize message wording.

## Dependencies
Depends on `../ClangTidyCheck.h` for the base class, diagnostic API, option storage types, and matcher callback signatures. Other dependencies are intentionally kept in the implementation file unless state types require them in the declaration.

## Integration Points
Included by the implementation and clang-tidy registration. The private method set is broad because the implementation keeps conversion classification inside the check class rather than anonymous free functions.

## Risks
Any new conversion category must update the header, implementation dispatch, options, and tests together. Private helper signatures expose many Clang AST types, so API changes can cause build failures.

## Test/Build Signals
Header build signals include successful declarations of `Expr`, `ASTContext`, `BuiltinType`, `ImplicitCastExpr`, `BinaryOperator`, `llvm::APSInt`, and option fields through included clang-tidy headers.
