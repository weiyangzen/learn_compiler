# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UnaryStaticAssertCheck.h

## Purpose
Declares the unary static assertion modernization check.

## Important APIs/Data Structures
`UnaryStaticAssertCheck` derives from `ClangTidyCheck`, has an inline constructor, gates on C++17, and overrides matcher registration and checking.

## Control Flow
The header defines a simple AST-based check lifecycle with no stored options.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-unary-static-assert`. The user-facing documentation link in the comment defines the externally expected behavior.

## Risks
No options or traversal override exist, so all selectivity must be handled by the implementation’s matcher and macro checks.

## Test/Build Signals
Build validates the C++17 gate and callback signatures. Tests should check unary support is not offered in earlier standards.
