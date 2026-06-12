# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStringViewCheck.cpp

## Purpose
Implements a C++17 check that suggests returning string views from functions that only return string literals, existing string views, or similar non-owning expressions.

## Important APIs/Data Structures
Important helpers include custom matcher `isOverloaded`, string-view replacement class keys, `getStringTypeMatcher`, `fixReturns`, `toStringViewTypeStr`, and `parseReplacementStringViewClass`.

## Control Flow
The matcher filters definitions returning `std::basic_string`, skips virtual/conversion/ignored/overloaded/template-specialized functions, validates return statements, and then rewrites return type declarations across redeclarations plus empty temporary returns.

## Dependencies
Depends on clang AST matchers, AST diagnostics desugaring, options utilities, and `llvm::StringMap`.

## Integration Points
Integrated as a modernize C++17 check with configurable ignored functions and per-character-type replacement class names.

## Risks
Risks include ABI/API changes from return type changes, overload-set ambiguity, imperfect detection of lifetime safety, and custom string aliases that are not covered by canonical type matching.

## Test/Build Signals
Build signals are matcher compilation and option serialization. Tests should cover overloaded functions, redeclarations, ignored regexes, wide/u8/u16/u32 strings, empty returns, and unsafe return expressions.
