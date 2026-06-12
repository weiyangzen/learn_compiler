# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StdNamespaceModificationCheck.cpp

## Purpose
Warns about user declarations that modify reserved standard namespaces such as `std` or POSIX-related namespaces, which can produce undefined behavior.

## Important APIs/Data Structures
`StdNamespaceModificationCheck` is a C++-only `ClangTidyCheck` matching declarations inside standard namespaces and emitting diagnostics from `check()`. Includes visible here: `StdNamespaceModificationCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchersInternal.h`. Defined functions/methods include `ast_matchers::internal::getTemplateSpecializationArgs`, `StdNamespaceModificationCheck::registerMatchers`, `clang::tidy::bugprone::StdNamespaceModificationCheck::check`. Declared classes include `template`, `or`, `template`, `template`, `or`, `template`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `modification of %0 namespace can result in undefined behavior`; `%0 namespace opened here`.

## Control Flow
Matcher registration locates namespace-scope declarations under `std`/related namespaces while allowing permitted specialization patterns; `check()` reports modifications that remain.

## Dependencies
Depends on AST matchers, namespace declarations, language options, and clang-tidy diagnostics. Includes visible here: `StdNamespaceModificationCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchersInternal.h`. Defined functions/methods include `ast_matchers::internal::getTemplateSpecializationArgs`, `StdNamespaceModificationCheck::registerMatchers`, `clang::tidy::bugprone::StdNamespaceModificationCheck::check`. Declared classes include `template`, `or`, `template`, `template`, `or`, `template`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `modification of %0 namespace can result in undefined behavior`; `%0 namespace opened here`.

## Integration Points
Runs during clang-tidy AST traversal and protects library namespace boundaries in user code.

## Risks
Correct behavior requires distinguishing forbidden declarations from allowed explicit specializations; namespace aliases and inline namespaces can complicate matching.

## Test/Build Signals
Signals include C++ gating, namespace matcher coverage, allowed-specialization exclusions, and diagnostic locations on offending declarations.
