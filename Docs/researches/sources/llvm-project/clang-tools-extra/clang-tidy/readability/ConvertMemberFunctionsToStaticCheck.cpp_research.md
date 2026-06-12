# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ConvertMemberFunctionsToStaticCheck.cpp

## Purpose
This implementation detects non-static member functions that do not use object state and can be static. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 211 lines long in this checkout.

## Important APIs/data structures
- includes `"ConvertMemberFunctionsToStaticCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/AST/DeclCXX.h"`, `"clang/AST/RecursiveASTVisitor.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Basic/SourceLocation.h"`, `"clang/Lex/Lexer.h"`
- declares `class FindUsageOfThis : public RecursiveASTVisitor`
- declares `class declaration`
- defines methods: `Lexer::makeFileCharRange`, `llvm::any_of`, `ConvertMemberFunctionsToStaticCheck::registerMatchers`, `Lexer::getSourceText`, `ConvertMemberFunctionsToStaticCheck::check`, `CharSourceRange::getCharRange`
- stores state/configuration fields: `bool Used = false;`
- diagnostic: "method %0 can be made static"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: cxxMethodDecl( isDefinition(), isUserProvided(), unless(anyOf( isVirtual(), isStatic(), hasTrivialBody(), isOverloadedOperator(), cxxConstructorDecl(), cxxDestructorDecl(), cxxConversionDecl(), isExplicitObjectMemberFunction(), isTemplate(), isDependentContext...
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"ConvertMemberFunctionsToStaticCheck.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/AST/DeclCXX.h"`
- source-level include dependency `"clang/AST/RecursiveASTVisitor.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/Basic/SourceLocation.h"`
- source-level include dependency `"clang/Lex/Lexer.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.

## Integration points
- paired header declares `ConvertMemberFunctionsToStaticCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/ConvertMemberFunctionsToStaticCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
