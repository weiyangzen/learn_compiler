# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ContainerSizeEmptyCheck.cpp

## Purpose
This implementation rewrites size comparisons used as emptiness tests to empty calls. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 431 lines long in this checkout.

## Important APIs/data structures
- includes `"ContainerSizeEmptyCheck.h"`, `"../utils/ASTUtils.h"`, `"../utils/Matchers.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Lex/Lexer.h"`, `"llvm/ADT/StringRef.h"`
- defines methods: `ContainerSizeEmptyCheck::storeOptions`, `ContainerSizeEmptyCheck::registerMatchers`, `ContainerSizeEmptyCheck::check`, `std::string`, `ContainerSizeEmptyCheck::ContainerSizeEmptyCheck`, `CharSourceRange::getTokenRange`, `FixItHint::CreateReplacement`
- uses clang-tidy options: `Options.get("ExcludedComparisonTypes", "::std::array"))) {}`; `Options.store(Opts, "ExcludedComparisonTypes",`
- diagnostic: "the 'empty' method should be used to check for emptiness instead of %0"
- diagnostic: "the 'empty' method should be used to check for emptiness instead of comparing to an empty object"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: cxxMemberCallExpr( argumentCountIs(0), on(expr(anyOf(hasType(ValidContainer), hasType(pointsTo(ValidContainer)), hasType(references(ValidContainer)))) .bind("MemberCallObject")), callee( cxxMethodDecl(hasAnyName("size", "length")).bind("SizeMethod")), WrongUse...
- registers matcher: callExpr( argumentCountIs(0), has(mapAnyOf(memberExpr, cxxDependentScopeMemberExpr) .with( hasObjectExpression( expr(anyOf(hasType(ValidContainer), hasType(pointsTo(ValidContainer)), hasType(references(ValidContainer)))) .bind("MemberCallObject")), anyOf(match...
- registers matcher: binaryOperation( hasAnyOperatorName("==", "!="), hasOperands(WrongComparend, STLArg), unless(hasEitherOperand(cxxConstructExpr( argumentCountIs(0), unless(hasType(qualType(hasCanonicalType(hasDeclaration( // 'equalsBoundNode' needs the 'ContainerDecl' binding ...
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"ContainerSizeEmptyCheck.h"`
- source-level include dependency `"../utils/ASTUtils.h"`
- source-level include dependency `"../utils/Matchers.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchers.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- source-level include dependency `"llvm/ADT/StringRef.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `ContainerSizeEmptyCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/ContainerSizeEmptyCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
