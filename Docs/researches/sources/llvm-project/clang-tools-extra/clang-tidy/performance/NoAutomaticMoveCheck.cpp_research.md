# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoAutomaticMoveCheck.cpp

## Purpose
This implementation detects return statements where automatic move is inhibited because the returned local is converted to a different return type. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 83 lines long in this checkout.

## Important APIs/data structures
- includes `"NoAutomaticMoveCheck.h"`, `"../utils/Matchers.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- defines methods: `NoAutomaticMoveCheck::registerMatchers`, `NoAutomaticMoveCheck::check`, `NoAutomaticMoveCheck::storeOptions`, `NoAutomaticMoveCheck::NoAutomaticMoveCheck`, `matchers::matchesAnyListedRegexName`
- uses clang-tidy options: `Options.get("AllowedTypes", ""))) {}`; `Options.store(Opts, "AllowedTypes",`
- diagnostic: "constness of '%0' prevents automatic move"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: traverse( TK_AsIs, returnStmt(hasReturnValue( ignoringElidableConstructorCall(ignoringParenImpCasts( cxxConstructExpr( hasDeclaration(anyOf(LValueRefCtor, ConstRefRefCtor)), hasArgument(0, ignoringParenImpCasts(declRefExpr( to(NonNrvoConstLocalVariable))))) .b...
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"NoAutomaticMoveCheck.h"`
- source-level include dependency `"../utils/Matchers.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `NoAutomaticMoveCheck` for module registration and external construction by clang-tidy factories.

## Risks
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoAutomaticMoveCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
