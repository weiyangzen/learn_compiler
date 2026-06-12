# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/DeprecatedIosBaseAliasesCheck.h

## Purpose
Declares the deprecated `std::ios_base` alias check.

## Important APIs/data structures
`DeprecatedIosBaseAliasesCheck` derives from `ClangTidyCheck`, has an inline constructor, supports only C++, and overrides matcher registration and checking.

## Control flow
The implementation matches typedef type locations and emits diagnostics/fix-its based on alias name.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration points
Registered in the modernize module. The class has no configurable options.

## Risks
No traversal override is declared, so behavior follows default clang-tidy traversal unless altered by the framework.

## Test/build signals
Build checks virtual override signatures. Tests should verify diagnostics for all five deprecated aliases.
