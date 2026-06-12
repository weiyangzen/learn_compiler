# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseTrailingReturnTypeCheck.cpp

## Purpose
Implements rewriting eligible functions and lambdas to use trailing return type syntax.

## Important APIs/Data Structures
Important APIs/data structures include `TransformLambda` option mapping, `UnqualNameVisitor`, token classification helpers, macro expansion helpers, `findTrailingReturnTypeSourceLocation`, `findReturnTypeAndCVSourceRange`, `keepSpecifiers`, and lambda insertion-location logic.

## Control Flow
The check registers function/friend and lambda matchers based on options. `check` handles lambdas separately, skips unsupported return types or unsafe collisions, computes the return type source range, preserves specifiers before `auto`, and inserts `-> return_type`.

## Dependencies
Depends on RecursiveASTVisitor, AST matchers, `Preprocessor`, raw lexer tokenization, and tooling fix-it text extraction.

## Integration Points
Integrated as a C++11 modernize check with options `TransformFunctions` and `TransformLambdas`.

## Risks
Risks are high around macro tokens, qualifier/specifier placement, unqualified-name lookup changes after moving the return type, function pointer return types, attributes, and lambdas with requires clauses.

## Test/Build Signals
Build signal is compatibility with clang lexical APIs. Tests should cover macros, cv/ref qualifiers, friend/static/inline/virtual specifiers, lambdas with requires/body insertion, auto returns, defaulted operators, and name-collision bailouts.
