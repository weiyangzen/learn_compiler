# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseEqualsDefaultCheck.cpp

## Purpose
Implements `modernize-use-equals-default`, replacing trivial user-provided special member function bodies with `= default`.

## Important APIs/Data Structures
Uses `CXXConstructorDecl`, `CXXDestructorDecl`, `CXXMethodDecl`, `CompoundStmt`, field/base collection helpers, and AST matchers that verify copy constructor and copy-assignment equivalence.

## Control Flow
Matchers bind destructors, default/copy constructors, and copy-assignment operators that could be defaulted. `check` skips macros, deleted/defaulted/implicit/template/late-parsed functions, non-compound bodies, non-empty non-assignment bodies, and bodies containing preprocessor directives. It validates copy construction/assignment copies every direct base and named field and does nothing else, then replaces the body with `= default` or `= default;`, removing copy-constructor initializers when needed.

## Dependencies
Depends on lexer utilities, modernize matchers utilities, AST context/matchers, and source text analysis.

## Integration Points
Registered as `modernize-use-equals-default`. Option `IgnoreMacros` defaults to true.

## Risks
Defaulting can change accessibility, exception specification, triviality, and union behavior; unions/union-like classes are skipped. Copy-operation validation is conservative but complex. Comments suppress fix-its for empty bodies.

## Test/Build Signals
Tests should cover default constructors, destructors, copy constructors, copy assignment, unions, templates, macros/directives, comments, public/out-of-line C++ pre-20 behavior, and initializer removal.
