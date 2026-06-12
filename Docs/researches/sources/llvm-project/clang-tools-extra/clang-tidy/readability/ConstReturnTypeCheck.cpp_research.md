# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ConstReturnTypeCheck.cpp

## Purpose
This implementation detects const-qualified return types by value where the const is redundant or harmful. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 146 lines long in this checkout.

## Important APIs/data structures
- includes `"ConstReturnTypeCheck.h"`, `"../utils/LexerUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Basic/SourceLocation.h"`, `"clang/Lex/Lexer.h"`, `<optional>`
- defines methods: `utils::lexer::getQualifyingToken`, `ConstReturnTypeCheck::storeOptions`, `ConstReturnTypeCheck::registerMatchers`, `ConstReturnTypeCheck::check`, `CharSourceRange::getCharRange`, `CharSourceRange::getCharRange`, `CharSourceRange::getCharRange`
- uses clang-tidy options: `Options.store(Opts, "IgnoreMacros", IgnoreMacros)`
- diagnostic: "return type %0 is 'const'-qualified at the top level, which may reduce code readability without improving const correctness"
- diagnostic: "could not transform this declaration"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: functionDecl(returns(isLocalConstQualified()), anyOf(isDefinition(), cxxMethodDecl(isPure())), // Overridden functions are not actionable. unless(cxxMethodDecl(isOverride()))) .bind("func"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"ConstReturnTypeCheck.h"`
- source-level include dependency `"../utils/LexerUtils.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/Basic/SourceLocation.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- source-level include dependency `<optional>`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `ConstReturnTypeCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.
- option-controlled macro suppression changes diagnostic coverage and must be tested in both modes.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/ConstReturnTypeCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
