# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/DeprecatedIosBaseAliasesCheck.cpp

## Purpose
Implements `modernize-deprecated-ios-base-aliases`, warning on deprecated `std::ios_base` member typedef names and fixing those with non-deprecated replacements.

## Important APIs/data structures
Defines `DeprecatedTypes` for `io_state`, `open_mode`, `seek_dir`, `streamoff`, and `streampos`. `getReplacementType` maps the first three to `iostate`, `openmode`, and `seekdir`.

## Control flow
`registerMatchers` binds `TypedefDecl` and `TypeLoc` uses of the deprecated aliases. `check` strips qualified type locations to the unqualified typedef, finds the name location, disables fixes for dependent types and macros, then emits replacement diagnostics when a replacement exists or a warning-only diagnostic otherwise.

## Dependencies
Depends on clang AST matchers, type locations, typedef declarations, source manager, and `llvm::StringSwitch`.

## Integration points
The header gates the check to C++. Fix-its replace only the alias token, preserving qualifiers such as `std::ios_base::`.

## Risks
Macro spelling locations can be diagnosed but not safely fixed. Dependent types may not have reliable replacement source ranges.

## Test/build signals
Tests should cover qualified and unqualified aliases, replacement and warning-only aliases, macro uses, dependent templates, and C++ gating.
