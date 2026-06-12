# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ExceptionEscapeCheck.cpp

Purpose
- Implements `bugprone-exception-escape`, warning when configured functions may allow exceptions to escape.

Important APIs/data structures
- Uses exception analysis helpers and options for ignored exception types and functions that should not throw.

Control flow
- Constructor parses option lists; matcher finds function declarations to analyze; `check()` computes escaping exceptions and diagnoses relevant functions.

Dependencies
- Depends on Clang exception analysis, ASTMatchers, and tidy option utilities.

Integration points
- Registered as `bugprone-exception-escape`; header exposes option vectors.

Risks
- Exception escape analysis is conservative and sensitive to noexcept, templates, unresolved calls, and configured ignores.

Test/build signals
- Tests should cover destructors, move/copy operations, `main`, `swap`, custom function lists, ignored exception types, noexcept, and dependent code.
