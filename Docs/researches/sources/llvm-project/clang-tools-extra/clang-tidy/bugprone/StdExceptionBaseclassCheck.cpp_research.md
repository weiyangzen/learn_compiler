# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StdExceptionBaseclassCheck.cpp

## Purpose
Reports exception-like classes that do not inherit from `std::exception`, nudging custom exceptions toward the standard base type.

## Important APIs/Data Structures
`StdExceptionBaseclassCheck` is a `ClangTidyCheck` using class declaration matchers for names or inheritance patterns that indicate exception classes. Includes visible here: `StdExceptionBaseclassCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `StdExceptionBaseclassCheck::registerMatchers`, `StdExceptionBaseclassCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `throwing an exception whose `; `type %0 is a template instantiation of %1`; `type defined here`.

## Control Flow
Matcher registration binds suspicious class declarations; `check()` diagnoses the class when it lacks the expected standard exception base.

## Dependencies
Uses AST matchers, C++ record declarations, base-class inspection, and clang-tidy diagnostics. Includes visible here: `StdExceptionBaseclassCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `StdExceptionBaseclassCheck::registerMatchers`, `StdExceptionBaseclassCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `throwing an exception whose `; `type %0 is a template instantiation of %1`; `type defined here`.

## Integration Points
Integrates as a C++ bugprone check over declarations, independent of throw sites.

## Risks
Name-based exception detection can false positive on non-exception classes and miss exceptions with project-specific naming; inheritance through aliases or templates can complicate recognition.

## Test/Build Signals
Signals include C++ declaration matching and diagnostics on class declarations; tests should include direct, indirect, and absent `std::exception` bases.
