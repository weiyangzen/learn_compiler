# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/InaccurateEraseCheck.cpp

## Purpose
Implements the check for the common erase/remove bug where a container `erase` call is passed only the iterator returned by a standard remove-like algorithm, so at most one element is erased instead of the whole removed range.

## Important APIs/Data Structures
The matcher binds the remove algorithm call as `alg`, the container `erase` call as `erase`, and the container `end` call as `end`. The diagnostic uses `Lexer` to create a fix-it that adds the missing end iterator argument.

## Control Flow
`registerMatchers` finds member `erase` calls whose first argument is a call to `std::remove`, `std::remove_if`, `std::unique`, or related algorithm forms and whose source range belongs to the same container end expression. `check` reads the bound nodes, computes the insertion point after the algorithm call, and warns that only one item may be removed while suggesting the comma and end iterator.

## Dependencies
Depends on the local header, `ASTMatchFinder`, and `Lexer`. It uses C++ member call expressions, standard algorithm callee names, `SourceManager`, and token ranges for the fix-it.

## Integration Points
Integrated as a pure AST clang-tidy check over standard-library idioms. It touches fix-it infrastructure and assumes source text for the existing `end` call is available.

## Risks
Risk centers on source text extraction and matching equivalent containers. Non-standard erase/remove wrappers or complicated container expressions may be missed, while unusual overloads named like the standard algorithms could need suppression by matcher precision.

## Test/Build Signals
Tests should cover `erase(remove(...))`, `erase(unique(...))`, correct two-argument erase calls, member versus free `end` spelling, macro locations, and fix-it text. Build signals are matcher compilation and stable `Lexer` range handling.
