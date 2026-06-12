# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ExceptionCopyConstructorThrowsCheck.cpp

Purpose
- Implements `bugprone-exception-copy-constructor-throws`, warning when a thrown object is copy-constructed by a copy constructor that is not `noexcept`.

Important APIs/data structures
- Uses a `cxxThrowExpr` matcher containing an `ignoringParenImpCasts(cxxConstructExpr(...))`.
- The inner construct expression must have a `cxxConstructorDecl(isCopyConstructor(), unless(isNoThrow()))` and is bound as `expr`.

Control flow
- `registerMatchers()` traverses `TK_AsIs` and finds throw expressions that materialize an exception object through a potentially throwing copy constructor.
- `check()` retrieves the bound expression and diagnoses at `getExprLoc()`.

Dependencies
- Depends on ASTContext, ASTMatchers, CXX construct expressions, throw expressions, and constructor exception-specification APIs.

Integration points
- Registered as `bugprone-exception-copy-constructor-throws`; C++-only in header.

Risks
- Correctness depends on `isNoThrow()` exception-spec evaluation for copy constructors.
- The matcher is throw-expression centered, not a class declaration audit; a throwing copy constructor is reported only when used in a throw expression.

Test/build signals
- Tests should cover thrown objects with noexcept and throwing copy constructors, parenthesized/cast throw operands, defaulted constructors, templates, and C++ language gating.
