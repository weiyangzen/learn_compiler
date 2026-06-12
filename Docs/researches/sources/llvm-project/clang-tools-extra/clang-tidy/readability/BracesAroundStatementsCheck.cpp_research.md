# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/BracesAroundStatementsCheck.cpp

## Purpose
This implementation requires braces around short control statements and can insert fix-its. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 174 lines long in this checkout.

## Important APIs/data structures
- includes `"BracesAroundStatementsCheck.h"`, `"../utils/BracesAroundStatement.h"`, `"../utils/LexerUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Lex/Lexer.h"`
- defines methods: `BracesAroundStatementsCheck::storeOptions`, `BracesAroundStatementsCheck::registerMatchers`, `BracesAroundStatementsCheck::check`, `BracesAroundStatementsCheck::findRParenLoc`, `BracesAroundStatementsCheck::checkStmt`, `BracesAroundStatementsCheck::onEndOfTranslationUnit`, `Lexer::GetBeginningOfToken`, `BracesAroundStatementsCheck::BracesAroundStatementsCheck`, `BracesAroundStatementsCheck::findRParenLoc`, `Lexer::getLocForEndOfToken`
- uses clang-tidy options: `Options.get("ShortStatementLines", 0U)) {}`; `Options.store(Opts, "ShortStatementLines", ShortStatementLines)`
- diagnostic: "statement should be inside braces"

## Control flow
- registers matcher: ifStmt().bind("if"), this)
- registers matcher: whileStmt().bind("while"), this)
- registers matcher: doStmt().bind("do"), this)
- registers matcher: forStmt().bind("for"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"BracesAroundStatementsCheck.h"`
- source-level include dependency `"../utils/BracesAroundStatement.h"`
- source-level include dependency `"../utils/LexerUtils.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchers.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `BracesAroundStatementsCheck` for module registration and external construction by clang-tidy factories.

## Risks
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/BracesAroundStatementsCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
