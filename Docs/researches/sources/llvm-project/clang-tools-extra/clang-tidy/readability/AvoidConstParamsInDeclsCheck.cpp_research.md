# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidConstParamsInDeclsCheck.cpp

## Purpose
This implementation removes redundant top-level const qualifiers from function parameter declarations. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 98 lines long in this checkout.

## Important APIs/data structures
- includes `"AvoidConstParamsInDeclsCheck.h"`, `"../utils/LexerUtils.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Lex/Lexer.h"`
- defines methods: `tidy::utils::lexer::getQualifyingToken`, `AvoidConstParamsInDeclsCheck::storeOptions`, `AvoidConstParamsInDeclsCheck::registerMatchers`, `AvoidConstParamsInDeclsCheck::check`, `CharSourceRange::getTokenRange`, `CharSourceRange::getTokenRange`
- uses clang-tidy options: `Options.store(Opts, "IgnoreMacros", IgnoreMacros)`
- diagnostic: "parameter %0 is const-qualified in the function "

## Control flow
- registers matcher: functionDecl(unless(isDefinition()), has(typeLoc(forEach(ConstParamDecl)))) .bind("func"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"AvoidConstParamsInDeclsCheck.h"`
- source-level include dependency `"../utils/LexerUtils.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchers.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `AvoidConstParamsInDeclsCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.
- option-controlled macro suppression changes diagnostic coverage and must be tested in both modes.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/AvoidConstParamsInDeclsCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
