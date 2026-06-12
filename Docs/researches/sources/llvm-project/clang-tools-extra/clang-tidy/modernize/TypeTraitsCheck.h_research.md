# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/TypeTraitsCheck.h

## Purpose
Declares the type-traits modernization check.

## Important APIs/Data Structures
`TypeTraitsCheck` derives from `ClangTidyCheck`, stores `IgnoreMacros`, and overrides matcher registration, checking, language support, traversal kind, and option storage.

## Control Flow
The class is enabled for C++14 and later and uses source-spelled traversal to operate on written trait syntax.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-type-traits`. The header documentation states the conversion from `traits<...>::type/value` to `traits_t` and `traits_v`.

## Risks
The header-level language gate permits C++14, but only a subset of transformations is valid before C++17; implementation must preserve that split.

## Test/Build Signals
Build verifies override compatibility. Tests should validate `IgnoreMacros` serialization and C++14/C++17 behavior split.
