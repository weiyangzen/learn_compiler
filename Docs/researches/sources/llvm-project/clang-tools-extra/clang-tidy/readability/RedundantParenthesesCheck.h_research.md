# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantParenthesesCheck.h

## Purpose
Declares the check that flags redundant parentheses around expressions.

## Important APIs/Data Structures
`RedundantParenthesesCheck` derives from `ClangTidyCheck`, has a constructor, option storage, matcher registration, and checking. It supports C++ and C99. Private state is `AllowedDecls`.

## Control Flow
The constructor reads allowed declaration patterns, the implementation registers expression matchers, and `check` removes redundant paren tokens.

## Dependencies
Includes `../ClangTidyCheck.h` and `clang/Basic/LangOptions.h`.

## Integration Points
Registered as `readability-redundant-parentheses`.

## Risks
The language support expression uses a bitwise OR on language option booleans as written. Any semantic expansion should preserve intended C/C++ support.

## Test/Build Signals
Build validates virtual methods. Tests should check language gating and `AllowedDecls` persistence.
