# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/UnnecessaryCopyInitializationCheck.cpp

## Purpose
This implementation detects local copy initialization from existing objects when a const reference would avoid a copy. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 388 lines long in this checkout.

## Important APIs/data structures
- includes `"UnnecessaryCopyInitializationCheck.h"`, `"../utils/DeclRefExprUtils.h"`, `"../utils/FixItHintUtils.h"`, `"../utils/LexerUtils.h"`, `"../utils/Matchers.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/Decl.h"`, `"clang/Basic/Diagnostic.h"`, and 1 more
- defines methods: `UnnecessaryCopyInitializationCheck::registerMatchers`, `UnnecessaryCopyInitializationCheck::check`, `UnnecessaryCopyInitializationCheck::handleCopyFromMethodReturn`, `UnnecessaryCopyInitializationCheck::handleCopyFromLocalVar`, `UnnecessaryCopyInitializationCheck::diagnoseCopyFromMethodReturn`, `UnnecessaryCopyInitializationCheck::diagnoseCopyFromLocalVar`, `UnnecessaryCopyInitializationCheck::maybeIssueFixes`, `UnnecessaryCopyInitializationCheck::storeOptions`, `matchers::matchesAnyListedRegexName`, `matchers::isReferenceToConst`, `UnnecessaryCopyInitializationCheck::UnnecessaryCopyInitializationCheck`, `matchers::isExpensiveToCopy`, and 1 more
- uses clang-tidy options: `Options.get("AllowedTypes", ""))),`; `Options.get("ExcludedContainerTypes", ""))) {}`; `Options.store(Opts, "AllowedTypes",`; `Options.store(Opts, "ExcludedContainerTypes",`
- diagnostic: "the %select{|const qualified }0variable %1 of type %2 is copy-constructed from a const reference%select{%select{ but is only used as const "
- diagnostic: "local copy %0 of the variable %1 of type %2 is never modified%select{"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: LocalVarCopiedFrom(anyOf( isConstRefReturningFunctionCall(), isRefReturningMethodCallWithConstOverloads(ExcludedContainerTypes))), this)
- registers matcher: LocalVarCopiedFrom(declRefExpr( to(varDecl(hasLocalStorage()).bind(OldVarDeclId)))), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"UnnecessaryCopyInitializationCheck.h"`
- source-level include dependency `"../utils/DeclRefExprUtils.h"`
- source-level include dependency `"../utils/FixItHintUtils.h"`
- source-level include dependency `"../utils/LexerUtils.h"`
- source-level include dependency `"../utils/Matchers.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"clang/AST/Decl.h"`
- source-level include dependency `"clang/Basic/Diagnostic.h"`
- source-level include dependency `<optional>`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `UnnecessaryCopyInitializationCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/UnnecessaryCopyInitializationCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
