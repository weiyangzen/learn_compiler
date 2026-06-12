# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/DeleteNullPointerCheck.cpp

## Purpose
This implementation detects redundant null checks immediately guarding delete expressions. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 76 lines long in this checkout.

## Important APIs/data structures
- includes `"DeleteNullPointerCheck.h"`, `"../utils/LexerUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Lex/Lexer.h"`
- defines methods: `DeleteNullPointerCheck::registerMatchers`, `DeleteNullPointerCheck::check`, `CharSourceRange::getTokenRange`, `CharSourceRange::getTokenRange`

## Control flow
- registers matcher: ifStmt(hasCondition(anyOf(PointerExpr, BinaryPointerCheckCondition)), hasThen(anyOf( DeleteExpr, DeleteMemberExpr, compoundStmt(anyOf(has(DeleteExpr), has(DeleteMemberExpr)), statementCountIs(1)) .bind("compound")))) .bind("ifWithDelete"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"DeleteNullPointerCheck.h"`
- source-level include dependency `"../utils/LexerUtils.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `DeleteNullPointerCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/DeleteNullPointerCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
