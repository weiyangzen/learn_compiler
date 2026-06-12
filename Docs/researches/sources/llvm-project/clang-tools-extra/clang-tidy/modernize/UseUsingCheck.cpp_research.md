# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseUsingCheck.cpp

## Purpose
Implements C++11 conversion from `typedef` declarations to `using` aliases, including multi-declarator typedefs and several complex source-spelling cases.

## Important APIs/Data Structures
Important structures include `TokenRangeInfo`, `RangeTextInfo`, source extraction helpers, function-pointer text recovery, leading/suffix comment handling, tag-declaration tracking, and state fields for multi-typedef groups.

## Control Flow
Matchers collect `TypedefDecl` and sibling `TagDecl` nodes. `check` resolves the parent declaration, filters macros/extern C/arrays, reconstructs the alias type text, handles comma-separated groups, preserves selected comments/pointer suffixes, and emits a replacement.

## Dependencies
Depends on clang AST matchers, lexer utilities, source manager APIs, and local `utils/LexerUtils.h`.

## Integration Points
Integrated as a C++11 modernize check with `IgnoreMacros` and `IgnoreExternC` options.

## Risks
Risks include source reconstruction around comments, function pointers, macros, anonymous tag declarations, overlapping source ranges for multi-typedefs, and stale per-check state across adjacent declarations.

## Test/Build Signals
Tests should cover simple typedefs, pointers/references, function pointers, anonymous structs/unions/enums, comments, comma-separated typedefs, macros, extern C filtering, and arrays warning-only behavior.
