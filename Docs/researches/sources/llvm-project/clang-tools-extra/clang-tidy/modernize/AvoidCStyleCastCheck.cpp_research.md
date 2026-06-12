# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidCStyleCastCheck.cpp

## Purpose
Implements `modernize-avoid-c-style-cast`, diagnosing C-style and selected functional casts and suggesting safer C++ named casts or constructor-call syntax where possible.

## Important APIs/data structures
Key helpers include `needsConstCast`, `pointedUnqualifiedTypesAreEqual`, `getReplaceRange`, `getDestTypeString`, and `sameTypeAsWritten`. It operates on `ExplicitCastExpr`, `CStyleCastExpr`, and `CXXFunctionalCastExpr`, preserving type spelling from source.

## Control flow
`registerMatchers` binds C-style casts except enum non-type-template artifacts and functional casts to builtin/reference/pointer destinations. `check` ignores macros, `void` casts, redundant same-type casts, non-C++ or Objective-C++ old-style cases, extern C blocks, and `.c` sources. It then classifies `CastKind` to choose `static_cast`, `const_cast`, `reinterpret_cast`, constructor syntax, or a generic named-cast diagnostic, adding parentheses around subexpressions when needed.

## Dependencies
Depends on clang AST matchers, lexer source extraction, language options, source manager, and cast-kind semantics.

## Integration points
The header exposes traversal behavior. Diagnostics mirror `-Wold-style-cast` locations while adding fix-its in safe cases.

## Risks
Cast replacement can change overload resolution or qualification semantics if classification is wrong. The implementation is conservative around macros, C files included as C++, extern C, Objective-C++, initializer-list construction, and const-removing bitcasts.

## Test/build signals
Tests should cover redundant casts, function pointer casts, constructor conversions, const removal, void pointer reinterpretation, C source suppression, macro suppression, and functional casts.
