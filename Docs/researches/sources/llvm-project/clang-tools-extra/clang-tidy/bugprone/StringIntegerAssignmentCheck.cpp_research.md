# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StringIntegerAssignmentCheck.cpp

## Purpose
Warns when integers are assigned or appended to strings where the integer will be interpreted as a character code rather than converted to decimal text.

## Important APIs/Data Structures
`StringIntegerAssignmentCheck` defines a local `CharExpressionDetector`, matchers for string assignment-like operations, and fix-it generation for char literals, string literals, or `std::to_string`/`std::to_wstring`. Includes visible here: `StringIntegerAssignmentCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `StringIntegerAssignmentCheck::registerMatchers`, `StringIntegerAssignmentCheck::check`, `FixItHint::CreateInsertion`. Declared classes include `CharExpressionDetector`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `an integer is interpreted as a character code when assigning `.

## Control Flow
The matcher binds string assignments/appends from integer expressions, excluding known character-producing calls like `tolower`/`toupper`; `check()` classifies the expression and emits an appropriate conversion fix.

## Dependencies
Uses AST matchers, expression constant evaluation, source locations, `FixItHint`, and string/wide-string type inspection. Includes visible here: `StringIntegerAssignmentCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Lex/Lexer.h`. Defined functions/methods include `StringIntegerAssignmentCheck::registerMatchers`, `StringIntegerAssignmentCheck::check`, `FixItHint::CreateInsertion`. Declared classes include `CharExpressionDetector`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `an integer is interpreted as a character code when assigning `.

## Integration Points
Integrates as a clang-tidy bugprone check over C++ string operations and provides source fixes for common numeric literal cases.

## Risks
Expression classification is heuristic; some integer-to-character assignments are intentional; fix-its must preserve wide-character context and source spelling.

## Test/Build Signals
Signals include matcher exclusions for case-conversion functions, `CharExpressionDetector` paths, and fix-it insertion for quoted chars, quoted strings, and `to_string` wrappers.
